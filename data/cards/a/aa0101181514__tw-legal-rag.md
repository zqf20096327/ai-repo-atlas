# aa0101181514/tw-legal-rag

⭐ 387 · Python · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/aa0101181514/tw-legal-rag) · [官网](https://dr-legal.com.tw) · 个人维护 · 中文 README

**台灣法律檢索 MCP 伺服器與 CLI：為 AI 工具提供裁判書與法條檢索**

由律師主持的法律偵探（Dr.Legal）提供的台灣法律檢索工具，包含 hosted MCP 伺服器與公開原始碼 CLI（twlegalrag）。後端為自建的 22,887,127 筆台灣裁判書語義檢索服務，另涵蓋現行法條、行政函釋與勞動裁決，提供語義檢索、案號精確調卷、審級關聯與引用白名單等機制。CLI 本身不呼叫 LLM，檢索結果打包成 bundle 供使用者接入自己的 AI 工具，並附 bundle 層級的引用字號檢查。免費使用，連接需登入法律偵探帳號，查詢記錄綁定帳號。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2,289 萬筆台灣裁判書語義檢索，附審級關聯與廢棄標記
- allowed_citations 引用白名單與 citation check 檢查引用字號是否在 bundle 內
- 支援 Claude、ChatGPT、Gemini CLI、Codex、Copilot 等 MCP 接入
- CLI 僅依賴 httpx/typer/rich，不呼叫 LLM

## 适用场景

- 在 Claude 或 ChatGPT 中用自然語言檢索台灣判決
- 核對 AI 回答引用的判決字號是否真實存在於檢索結果
- 查詢現行法條條文原文與行政函釋效力狀態
- 追蹤判決的上下審級關聯與是否被廢棄

## 场景标签

`RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L13: > **免費、免 API key，連接時登入法律偵探帳號** 的台灣法律 MCP 伺服器：在 Claude、ChatGPT、Gemini CLI、Microsoft 365 Copilot、Codex、Cursor 加入
> L45: does **not** generate legal advice, does **not** call any LLM, and does **not**
> L52: 繁中：Taiwan Legal RAG CLI 是一個公開原始碼命令列工具,連接法律偵探建置的 2,289 萬筆

## 星数曲线

```mermaid
xychart-beta
    title "aa0101181514/tw-legal-rag 星数(近 16 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 328 --> 392
    line [333, 344, 345, 346, 347, 348, 350, 351, 353, 356, 357, 359, 361, 382, 387, 387]
```

2026-11-06 333 → 2026-12-06 387（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `eb966f7f9ae9` · [字段定义](../../DATASET.md)*
