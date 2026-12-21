# Loop 安裝精靈 · Loop Setup Wizard

## 客戶直接安裝 · install-2026.12.21

在要使用的 OpenClaw 工作區安裝（需 Git，工具腳本使用 Python 3）。先核對來源，以下兩行分別為安裝和檢查：

```sh
openclaw skills install git:JasperYang0609/loop-setup-wizard-skill@install-2026.12.21
openclaw skills info loop-setup-wizard
```

`skills info` 應顯示可用且來源為目前工作區。若已有同名技能，先停下來備份原目錄與設定，再由管理員確認升級；不要強制覆蓋。Git 版不會自動追蹤新版本。

新對話可說：「用 Loop 精靈幫我規劃每週報告，先給規格，不啟動排程。」它會先釐清成功條件、工具與人工批准點，不會自行授權外部操作。

用引導問答把反覆改進的任務整理成可驗收的規格、停止條件與提示詞。
