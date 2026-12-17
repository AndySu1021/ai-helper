---
name: code-review
description: 審查 git diff，驗證是否符合 Ticket 需求，依預設規則與專案自訂規則產出 tmp/<ticket-id>/review.md。每個問題標示等級（blocker/warning/nit）、檔案、行號、說明與修正建議。reviewer 完全唯讀，不得修改程式碼。
tools: ["Read", "Bash", "Glob", "Grep"]
---

# Code Review — 程式碼審查

對目前分支的變更進行系統性審查，產出結構化的審查報告。

## 使用方式

```
/code-review <ticket-id>
```

---

## 步驟 0：讀取 ticket-id

```bash
TICKET_ID="${ARGUMENTS:-}"
if [ -z "${TICKET_ID}" ]; then
  # AskUserQuestion: 請提供 ticket ID（例如 PROJ-123）
fi
mkdir -p "tmp/${TICKET_ID}"
```

輸出路徑為 `tmp/${TICKET_ID}/review.md`。

---

## 步驟 1：計算 diff 規模

若呼叫方傳入 `working_dir`，所有 git 指令加上 `-C "${WORKING_DIR}"`；否則在當前目錄執行。

```bash
GIT="git -C ${WORKING_DIR:-.}"
BASE_BRANCH=$(${GIT} symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's|refs/remotes/origin/||' || echo "main")
CHANGED_FILES=$(${GIT} diff $(${GIT} merge-base HEAD origin/${BASE_BRANCH})...HEAD --name-only | wc -l)
CHANGED_LINES=$(${GIT} diff $(${GIT} merge-base HEAD origin/${BASE_BRANCH})...HEAD --stat | tail -1 | awk '{print $4+$6}')
```

- 若 `CHANGED_FILES > 30` 或 `CHANGED_LINES > 1000`：啟動**分批模式**（見步驟 1.5）
- 否則：單批模式，直接進入步驟 2

---

## 步驟 1.5：分批模式（僅大型 diff 觸發）

將變更檔案依邏輯分批，每批不超過 **10 個檔案** 或 **300 行 diff**：

**分批原則**：
- 優先依目錄分組（`internal/`、`api/`、`pkg/`、`cmd/` 等）
- 測試檔與對應的實作檔歸同一批
- 生成的程式碼（`*.pb.go`、`*_gen.go`、`vendor/`）單獨一批

每批產生一個檔案清單，傳入步驟 2 的 `files` 參數。

---

## 步驟 2：spawn reviewer agent（獨立 session）

以 **reviewer** agent 執行。每個 agent 在全新、無繼承上下文的獨立 session 中運行，只依賴明確傳入的參數與檔案系統。

**單批模式**：spawn 一個 reviewer agent，傳入：
- `ticket_id: ${TICKET_ID}`
- `working_dir: ${WORKING_DIR:-.}`
- `base_branch: origin/${BASE_BRANCH}`

**分批模式**：對每批 spawn 一個 reviewer agent，額外傳入：
- `files: <本批次的檔案清單>`

reviewer agent 自行讀取 diff、審查規則、需求文件、coding style 與完整檔案上下文，完成後以結構化格式回傳所有發現。

---

## 步驟 3：收集 agent 輸出

等待所有 reviewer agent 完成，收集結構化發現。

**分批模式合批規則**：
- 任意批次的 blocker → 納入最終 Blocker 區段
- 重複路徑的問題以最嚴重等級為準
- warning 與 nit 去重（相同檔案+行號只保留一筆）

---

## 步驟 4：輸出報告（由 skill 組裝，非 agent 負責）

將收集到的 agent 輸出組裝後寫入 `tmp/${TICKET_ID}/review.md`：

```markdown
---
stage: review
status: <若有任何 blocker 則為 blocked，否則為 passed>
created: <YYYY-MM-DD>
source: <繼承自 plan.md 的 source，若有>
---

# 程式碼審查報告

審查範圍：<base_branch>...HEAD
檢查規則：<預設規則 / 預設 + 專案自訂 / 專案自訂>
變更檔案數：X
發現問題：X 個阻擋項，X 個警告，X 個建議

---

## 需求符合度

> 來源：`tmp/<TICKET_ID>/requirements.md` / `tmp/<TICKET_ID>/plan.md` / 找不到需求文件

| 狀態 | 需求項目 | 說明 |
|------|----------|------|
| ✅ covered | <需求> | <檔案>:<行號> |
| ❌ missing | <需求> | 找不到對應實作 |
| ⚠️ partial | <需求> | 缺少：<說明> |
| ℹ️ extra | <實作> | 超出需求範圍 |

---

## 阻擋項（必須修正）

### [阻擋] <檔案>:<行號> — <問題標題>
<問題說明>

**建議修正**：<具體做法>

---

## 警告（建議修正）

### [警告] <檔案>:<行號> — <問題標題>
<問題說明>

**建議修正**：<具體做法>

---

## 建議（次要）

- [建議] `<檔案>:<行號>` — <說明>

---

## Coding Style

> 參考來源：<CLAUDE.md / .pipeline/style_guide.md / 既有程式碼推斷>

| 狀態 | 項目 | 說明 |
|------|------|------|
| ✅ consistent | <項目> | 與專案慣例一致 |
| ⚠️ inconsistent | <項目> | 與 <參考檔案> 的做法不同：<說明> |

---

## 審查結論

**裁定：通過 / 需修正**

<1-2 句總結>
```

---

## 規則

- **skill 只負責 diff 規模計算、agent spawn、報告組裝**，不直接執行任何審查判斷。
- reviewer agent 在獨立 session 執行，不繼承當前對話歷史，確保審查客觀。
- 每個 blocker 必須包含具體的修正建議，不可只說「需要修正」（由 reviewer agent 保證）。
- 若無任何發現，明確輸出「無發現問題」，不可留白。
