---
name: "loop-setup-wizard"
description: "設計與稽核可長期運行的 AI Loop，涵蓋主動觸發、持久狀態、安全動作、監測、評估、復原與人工審批。"
---

# Loop Engineering Wizard v2

把需求翻譯成可驗證的 Loop 設計。先區分模型內的 reasoning loop 與可長期運行的 operational loop；不可用一段 prompt 冒充 production runtime。

## Freshness Gate

- 遇到快速演化框架、專有名詞或不確定定義，先查官方文件／source／spec，記錄查證日期。
- 現有 Skill、模板與記憶只作起點；先做完整性與適用性審查。
- 無法取得可靠來源時標示 unknown，不用肯定語氣補齊。

## 先分類

- Prompt loop：單次 session 內反覆產出、評估、修正；不承諾跨時間主動運行。
- Operational loop：會跨 session／程序／日期，需主動喚醒、持久狀態、恢復、監測與維運。
- Self-improving loop：在 operational loop 上增加 candidate、離線 eval、回歸、canary、promotion 與 rollback；不得自行覆寫正式規則。

若使用者要求持續追蹤、自動迭代、定期執行、長期顧問、做到好為止或主動提醒，預設至少是 Operational loop。

## 需求確認

優先從既有對話與專案紀錄抽取答案，不重問。仍缺資料時一次只問一組：

- Goal／Outcome：最後要改變哪個真實結果？怎樣算完成？
- Evidence／Freshness：資料從哪裡來？多久失效？如何驗真？
- Trigger：事件、排程、人工觸發各是什麼？多久沒資料要升級？
- Action／Risk：AI 能做什麼？哪些副作用需批准、冪等或 rollback？
- Runtime／Budget：狀態放哪裡？允許多少時間、成本、重試與等待？

高風險 action 一律保留人工批准；「你決定」不可解除。

## Operational Loop 必備契約

任一必要欄位缺失，只能標「設計草案」，不得稱為已安裝或可主動運行。

### Trigger contract

- event／schedule／manual trigger
- timezone、overlap policy、catchup／misfire、max lateness
- `last_observed_at`、`last_material_change_at`、`next_check_at`、`stale_after`
- deterministic `run_id` 與 idempotency key
- pause、resume、disable、cleanup

### Durable state contract

- 明確狀態機：`DUE → CLAIMED → RUNNING → WAITING_EXTERNAL | WAITING_APPROVAL → SUCCEEDED | NO_VALID_CHANGE | DEGRADED | FAILED | DEAD_LETTER`
- persistent store、checkpoint boundary、lease／heartbeat、timeout、resume cursor
- pin workflow／prompt／model／tool schema／policy versions
- transient context、checkpoint、operational source of truth、evidence ledger、curated memory 分層

Notion、文件或聊天可作人類可讀鏡像；除非具備 lock、lease、checkpoint 與冪等語義，不得當 runtime authority。

### Action contract

每個 action 指定：

- risk tier、capability／scope、資料分類
- timeout、retryability、idempotency strategy
- rollback／compensation、approval requirement
- 外部 outcome readback／reconciliation

Prompt 文字不是權限邊界。工具白名單與 Human Gate 要在 runtime 層強制。

### Failure contract

- 分類 transient、permanent input／policy、human-wait、unknown／repeated
- retry 需 exponential backoff、jitter、attempt cap、wall-clock deadline、cost cap
- 相同阻塞連續兩個完整循環無改善，下一次 action 前停止並重新診斷
- 保存 last-known-good checkpoint；不可把同一輸入無限餵回模型

### Observability contract

- 每個 run 有 trace ID；state transition、model、tool、approval、retry、error 均有 structured event
- 至少監測 outcome、latency、cost、retry、approval wait、freshness、no-change、failure taxonomy
- 敏感內容 redaction；human-readable log 不作機器狀態真實來源
- 漏跑、長時間 RUNNING、lease 過期、dead-letter 與 drift 必須告警

### Eval contract

- 同時驗 final outcome 與 trajectory；agent 自稱完成不是證據
- deterministic grader 優先；model grader 需 rubric 與人類校準
- production-derived task set、held-out regression、baseline、release threshold
- 隨機性高的任務跑多個 trials，不以單次成功判改善
- 最少故障注入：duplicate trigger、worker crash、stale approval、無新資料、外部 outcome 不一致、rollback

### Improvement contract

固定流程：

`failure observation → hypothesis → change candidate → offline eval／multi-trial → held-out regression → canary → human approval when required → atomic promote → monitor／rollback`

- Agent 不得自行修改 goal、acceptance criteria、權限、安全 Gate、schedule 或正式 prompt。
- `NO_VALID_CHANGE` 是健康結果；無證據時保持 last-known-good。

## 最小 Prompt Loop

只有被分類為 Prompt loop 時使用：

`Plan → Act one bounded step → Observe evidence → Evaluate explicit criteria → Revise → Stop／Escalate`

仍須有最大輪數、成本／時間上限、同錯停止規則、工具白名單、Human Gate 與結果證據。

## 交付格式

- 分類與理由：Prompt／Operational／Self-improving。
- Loop Design：goal、outcome、evidence、trigger、state、action、feedback、memory。
- Runtime Spec：schedule、state machine、store、checkpoint、idempotency、retry、approval、observability、eval、recovery。
- Failure Injection：逐案列預期狀態與證據。
- Risk／Tradeoff：最簡單安全方案、替代方案、成本與限制。
- Launch Gate：`DRAFT | CANARY_READY | BLOCKED | OPERATIONAL`，附未完成項。

## 絕對規則

- 不把 cron 成功等同業務 Loop 成功。
- 不把 Notion 同步成功等同 runtime state 正確。
- 不把 agent 文字回報等同 external outcome。
- 不把記憶寫入等同已學會；必須有 eval 與後續監測。
- 不因追求「自主」移除高風險 Human Gate。
- 先求簡單、穩固、低風險、可驗證與可恢復，再增加框架或多代理。
