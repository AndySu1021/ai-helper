---
name: develop
description: 完整開發 loop：test-writer → implementer → code-review + security-scan（並行獨立 session）→ 若有 blocker 則帶著 blocker 清單回到 test-writer，最多重跑 3 輪。全部通過後建立 GitLab MR。
tools: ["Read", "Write", "Bash", "Glob", "Grep", "AskUserQuestion"]
---

# Develop — 完整實作 Loop

從 TDD 實作到 MR 建立的完整流程。每輪包含：撰寫測試 → 實作 → 程式碼審查 + 安全掃描。
發現 blocker 後帶著問題清單回到 test-writer 補測試，最多執行 3 輪。

## 使用方式

```
/develop <ticket-id>
```

---

## 步驟 0：初始化

```bash
TICKET_ID="${ARGUMENTS:-}"
if [ -z "${TICKET_ID}" ]; then
  echo "❌ 請提供 ticket ID，例如：/develop PROJ-123"
  exit 1
fi
mkdir -p "tmp/${TICKET_ID}"
```

確認 `tmp/${TICKET_ID}/plan.md` 存在，否則立即停止：

```
❌ Develop 無法啟動

tmp/<ticket-id>/plan.md 不存在。
請先執行 /plan-writer <ticket-id> 產生實作計畫後再試。
```

讀取設定值：

```bash
PLAN_COVERAGE=$(grep '^min_coverage:' "tmp/${TICKET_ID}/plan.md" 2>/dev/null | awk '{print $2}')
IS_BUGFIX=$(grep '^bugfix:' "tmp/${TICKET_ID}/plan.md" 2>/dev/null | awk '{print $2}')
MIN_COVERAGE=${PLAN_COVERAGE:-80}
[ "${IS_BUGFIX}" = "true" ] && [ -z "${PLAN_COVERAGE}" ] && MIN_COVERAGE=60

LOOP_MAX=3
LOOP_COUNT=0

# 讀取上次的 loop 計數（支援從中斷處繼續）
[ -f "tmp/${TICKET_ID}/.dev-loop-count" ] && \
  LOOP_COUNT=$(cat "tmp/${TICKET_ID}/.dev-loop-count")
```

---

## 主 Loop

每輪開始時：

```bash
LOOP_COUNT=$((LOOP_COUNT + 1))
echo "${LOOP_COUNT}" > "tmp/${TICKET_ID}/.dev-loop-count"
```

若 `LOOP_COUNT > LOOP_MAX`，立即停止：

```
❌ 已達最大重試次數（3 輪）

連續 3 輪審查後仍有 blocker，需要人工介入。

請檢閱：
  tmp/<ticket-id>/blockers-<N>.md   — 歷輪 blocker 清單
  tmp/<ticket-id>/review-<N>.md     — 歷輪程式碼審查報告
  tmp/<ticket-id>/security-<N>.md   — 歷輪安全掃描報告
```

---

### Step 3.1 — 撰寫測試（test-writer agent）

記錄基準點：

```bash
git rev-parse HEAD > "tmp/${TICKET_ID}/.test-baseline"
```

以 **test-writer** agent 執行，傳入：
- `tmp/${TICKET_ID}/plan.md`
- `tmp/${TICKET_ID}/schema.md`（若存在）
- `tmp/${TICKET_ID}/blockers-${PREV_COUNT}.md`（`LOOP_COUNT > 1` 時傳入，`PREV_COUNT = LOOP_COUNT - 1`）
- ticket-id

**test-writer 在 `LOOP_COUNT > 1` 時的任務**：除了原始計畫外，必須針對 `blockers.md` 中每個 blocker 新增或修改能覆蓋該問題的 test case。

驗證測試檔案已產生：

```bash
TEST_BASELINE=$(cat "tmp/${TICKET_ID}/.test-baseline")

# 確認 test-report.md 已產生
[ -f "tmp/${TICKET_ID}/test-report.md" ] || { echo "ERROR: test-report.md 未產生"; exit 1; }

# 確認有實際的測試檔案被寫入
CHANGED_TEST_FILES=$(git diff --name-only "${TEST_BASELINE}" -- '**/*_test.go')
[ -z "${CHANGED_TEST_FILES}" ] && echo "ERROR: test-writer 未產生測試檔案" && exit 1
```

---

### test-reviewer 預審

以 **test-reviewer** agent 執行，傳入 ticket-id。等待寫入 `tmp/${TICKET_ID}/test-review.md`，讀取 `verdict`：

**`verdict: auto`** → 直接進入 Step 3.2。

**`verdict: human`** → 顯示人工關卡：

```
══════════════════════════════════
人工關卡：測試確認（第 <N> 輪）
══════════════════════════════════
測試撰寫完成，請審閱：
  tmp/<ticket-id>/test-report.md
  tmp/<ticket-id>/test-review.md

確認以下事項：
- 測試案例是否涵蓋 plan.md 中所有需求
- 邊界條件是否齊全
- 若為第 2 輪以後，blocker 是否已有對應測試

回覆「確認」繼續，或說明需要調整的測試。
══════════════════════════════════
```

以 `AskUserQuestion` 等待確認。若使用者要求調整，重新執行 test-writer（此輪最多重跑 2 次）。

---

### Step 3.2-3.3 — 實作（implementer agent）

以 **implementer** agent 執行，傳入：
- `tmp/${TICKET_ID}/plan.md`
- `tmp/${TICKET_ID}/schema.md`（若存在）
- ticket-id

**測試檔不可變驗證**（implementer 完成後）：

```bash
TEST_BASELINE=$(cat "tmp/${TICKET_ID}/.test-baseline")
MODIFIED=$(git diff --name-only "${TEST_BASELINE}" -- '**/*_test.go')
if [ -n "${MODIFIED}" ]; then
  echo "❌ 測試檔案已被修改，請人工確認後從 Step 3.1 重新執行。"
  exit 1
fi
```

**覆蓋率驗證**（`impl_retry_count` 與外層 loop 獨立，上限 3）：

```bash
CHANGED_PACKAGES=$(git diff --name-only HEAD~1 2>/dev/null || git diff --cached --name-only \
  | grep '\.go$' | grep -v '_test\.go$' \
  | xargs -I{} dirname {} | sort -u | sed 's|^|./|' | tr '\n' ',' | sed 's/,$//')
[ -z "${CHANGED_PACKAGES}" ] && CHANGED_PACKAGES="./..."

go test -coverprofile="tmp/${TICKET_ID}/.coverage.out" -coverpkg="${CHANGED_PACKAGES}" ./...
COVERAGE=$(go tool cover -func="tmp/${TICKET_ID}/.coverage.out" | \
  grep "^total:" | awk '{print $3}' | tr -d '%')
```

若覆蓋率不足或測試失敗，重新執行 implementer（此輪最多 3 次，與外層 loop 獨立計數）。
超過上限則停止，提示人工介入。

---

### Step 3.4 — 審查（並行，獨立 session）

**前置：執行安全掃描工具**（在並行審查前完成）：

```bash
GIT="git -C ${WORKING_DIR:-.}"
BASE_BRANCH=$(${GIT} symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's|refs/remotes/origin/||' || echo "main")
bash skills/security-scan/scripts/run-scanners.sh
```

腳本結果輸出至 `tmp/.security-raw/`；工具未安裝時自動略過並記錄，不中止流程。

**並行執行**（兩個 agent 同時啟動，互不依賴）：

**reviewer agent**（獨立 session）傳入：
- ticket-id
- `base_branch: origin/<main>`

**security-auditor agent**（獨立 session）傳入：
- 目前分支的 git diff
- `tmp/.security-raw/` 掃描結果（已於前置步驟執行）

等待兩個 agent 都完成。

**歷史檔命名**（每輪覆寫 canonical 檔，同時保留版本）：

```bash
# 儲存本輪報告
cp "tmp/${TICKET_ID}/review.md"   "tmp/${TICKET_ID}/review-${LOOP_COUNT}.md"
cp "tmp/${TICKET_ID}/security.md" "tmp/${TICKET_ID}/security-${LOOP_COUNT}.md"
```

---

### Blocker 判斷與 Loop 決策

```bash
REVIEW_STATUS=$(grep '^status:' "tmp/${TICKET_ID}/review.md" | awk '{print $2}')
SECURITY_STATUS=$(grep '^status:' "tmp/${TICKET_ID}/security.md" | awk '{print $2}')
```

**若無 blocker**（兩者皆非 `blocked`）→ 進入 Step 3.5。

**若有 blocker** → 收集並寫入 `tmp/${TICKET_ID}/blockers-${LOOP_COUNT}.md`：

```markdown
---
loop: <N>
created: <YYYY-MM-DD>
---

# Blocker 清單（第 <N> 輪）

## 來自程式碼審查

<從 review.md 複製所有 blocker 項目>

## 來自安全掃描

<從 security.md 複製所有 blocker 項目>
```

顯示：

```
══════════════════════════════════
❌ 第 <N> 輪審查發現 blocker
══════════════════════════════════
程式碼審查：<X 個 blocker>
安全掃描：<X 個 blocker>

詳細內容：tmp/<ticket-id>/blockers-<N>.md

下一輪（第 <N+1> 輪）test-writer 將針對這些 blocker 補充測試。
══════════════════════════════════
```

回到 Loop 頂部。

---

## Step 3.5 — 建立 MR

執行 `/gitlab-mr` 的完整邏輯（glab CLI 建立 MR，步驟詳見 gitlab-mr skill）。

---

## 完成輸出

```
══════════════════════════════════
✅ Develop 完成（共 <N> 輪）
══════════════════════════════════
所有審查通過，MR 已建立。

MR URL：<URL>

交接檔：
  tmp/<ticket-id>/plan.md
  tmp/<ticket-id>/review-<N>.md
  tmp/<ticket-id>/security-<N>.md
══════════════════════════════════
```

---

## 規則

- `plan.md` 必須存在才可執行。
- 外層 loop 最多 3 次，與 implementer 內部 retry（最多 3 次）**獨立計算**，互不影響。
- **develop 不支援大型 diff 分批審查**（>30 個檔案或 >1000 行）。大型 diff 請改用獨立的 `/code-review` 和 `/security-scan`，它們各自有分批模式。
- 測試檔被修改時必須停止，不可繼續。
- 人工關卡不可跳過。
- review.md 與 security.md 保留 canonical（最新輪）與版本歷史（`-N` 後綴）兩份。
- 安全掃描工具（gitleaks、semgrep）未安裝時記錄並繼續，不中止流程（同 security-scan 規則）。
