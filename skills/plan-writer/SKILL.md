---
name: plan-writer
description: 依需求摘要撰寫結構化實作計畫，輸出至 tmp/<ticket-id>/plan.md。計畫必須包含目標、範圍、影響檔案、DB Schema 異動、API 異動、測試策略與風險。complexity: high 時自動分析拆分建議。
tools: ["Read", "Write", "Bash", "AskUserQuestion"]
---

# Plan Writer — 實作計畫撰寫

依需求摘要撰寫可供後續階段使用的結構化實作計畫。**使用前必須先執行 `/brainstorm`**，本 skill 完全以 `requirements.md` 為輸入來源，不重複詢問需求。

## 使用方式

```
/plan-writer <ticket-id>
```

---

## 步驟 0：讀取 ticket-id

```bash
TICKET_ID="${ARGUMENTS:-}"
if [ -z "${TICKET_ID}" ]; then
  echo "❌ 請提供 ticket ID，例如：/plan-writer PROJ-123"
  exit 1
fi
mkdir -p "tmp/${TICKET_ID}"
```

---

## 步驟 1：前置確認

**若 `tmp/${TICKET_ID}/requirements.md` 存在** → 直接讀取，繼續步驟 2。

**若不存在** → 以 `AskUserQuestion` 顯示警告並詢問：

```
⚠️  未找到 tmp/<ticket-id>/requirements.md

建議先執行 /brainstorm <ticket-id> 完成需求討論，以確保計畫涵蓋所有邊界條件。
若需求簡單，也可直接描述，我來產生計畫。

請選擇：
```

- **選項 1：我要先執行 /brainstorm** → 立即停止，不繼續。
- **選項 2：直接描述需求** → 以 `AskUserQuestion` 詢問需求內容，收到後將描述存入 `tmp/${TICKET_ID}/requirements.md`（`status: inline`），繼續步驟 2。

inline requirements.md 格式：

```markdown
---
stage: requirements
status: inline
created: <YYYY-MM-DD>
complexity: <從描述自動推斷：low / medium / high，預設 medium>
source: ""
---

# 需求摘要：<從描述提取功能名稱>

## 目標

<使用者描述的內容>

## 範圍內
- <從描述推斷>

## 範圍外（明確排除）
- （未指定）

## 邊界條件
- （未指定，請在實作時留意）
```

讀取 `complexity` 欄位：

```bash
COMPLEXITY=$(grep '^complexity:' "tmp/${TICKET_ID}/requirements.md" | awk '{print $2}' || echo "medium")
```

---

## 步驟 2：執行 plan-writer agent

**`complexity: low`** → 以 **plan-drafter** agent 執行一次（`perspective: default`），輸出至 `tmp/${TICKET_ID}/plan.md`，直接進入步驟 2.5。

**`complexity: medium` 或 `high`** → 並行以 **plan-drafter** agent 執行三次，附加不同視角：

- **Agent 1**：`perspective: default`，輸出 `tmp/${TICKET_ID}/plan-draft-1.md`
- **Agent 2**：`perspective: critical`，輸出 `tmp/${TICKET_ID}/plan-draft-2.md`
- **Agent 3**：`perspective: minimal`，輸出 `tmp/${TICKET_ID}/plan-draft-3.md`

三份 draft 完成後整合：
1. 以 `plan-draft-1.md` 為基礎
2. 將 `plan-draft-2.md` 中的遺漏/潛在問題納入風險表或影響範圍
3. 將 `plan-draft-3.md` 中標為「可 defer」的項目移入「排除」區段並備注原因
4. 生成 `tmp/${TICKET_ID}/plan.md`，frontmatter 加入：`reviewed_by: plan-draft-1, plan-draft-2, plan-draft-3`

---

## 步驟 2.5：拆分建議（僅 complexity: high 觸發）

讀取已產生的 `tmp/${TICKET_ID}/plan.md`，統計：
- 影響檔案數量（`## 影響檔案` 表格列數）
- 實作步驟數量（`## 實作順序` 項目數）
- 是否存在可獨立交付的子功能（DB 異動與 API 異動各自獨立）

若符合以下任一條件，產出拆分建議：
- 影響檔案 > 10
- 實作步驟 > 8
- DB Schema 異動與 API 異動互不依賴，可分批交付

顯示拆分建議並以 `AskUserQuestion` 詢問：

```
══════════════════════════════════
⚠️  這個功能建議拆分為多個 ticket
══════════════════════════════════
原因：<影響範圍過大 / 存在可獨立交付的子功能>

建議拆分為：

[Sub-task 1] <名稱>
  範圍：<說明>
  複雜度：low / medium
  前置條件：無

[Sub-task 2] <名稱>
  範圍：<說明>
  複雜度：low / medium
  前置條件：依賴 Sub-task 1

執行順序：Sub-task 1 → Sub-task 2 → ...
══════════════════════════════════

是否按建議拆分，分開執行各 ticket？
```

**選項 1：按建議拆分** → 停止，輸出：

```
已停止。請對每個 sub-task 分別執行：
  /brainstorm <sub-ticket-id>
  /plan-writer <sub-ticket-id>
```

**選項 2：繼續（不拆分）** → 保留現有 plan.md，直接進入步驟 3。

若不符合拆分條件，直接進入步驟 3。

---

## 步驟 3：完成

輸出：

```
══════════════════════════════════
✅ 計畫撰寫完成
══════════════════════════════════
tmp/<ticket-id>/plan.md 已產生。

建議後續步驟：
  /implement <ticket-id>    TDD 實作
══════════════════════════════════
```

---

## 規則

- `requirements.md` 不存在時，以 `AskUserQuestion` 提供兩個選項：先執行 `/brainstorm` 或直接描述需求進入 inline 模式（見步驟 1）。
- 計畫必須根據實際程式碼探索結果撰寫，不可憑空假設影響範圍。
- `## DB Schema 異動` 與 `## API 異動` 兩個區段為必填，若無異動須明確填寫「無異動」。
