# aa0101181514/tw-legal-rag

⭐ 398 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/aa0101181514/tw-legal-rag) · [官网](https://dr-legal.com.tw) · 个人维护 · 中文 README

**给 AI 助手接入台湾法律检索的 MCP 服务器与 CLI**

提供 MCP 端点与 Python CLI（twlegalrag）两种接入方式，连接 Dr.Legal 的 2,293 万笔台湾裁判书语义检索服务，另覆盖现行法规、行政函释与劳动裁决。提供裁判检索、全文调阅、审级关联（case_history）、引用白名单（allowed_citations）与 bundle 层级引用检查六个工具。本体不调用 LLM、不生成法律意见，答案由用户自行选择的 AI 生成；需登录 Dr.Legal 免费账号，REST 与 MCP 均需凭证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 端点可接入 Claude、ChatGPT、Gemini CLI、Codex、Cursor、Microsoft 365 Copilot
- 语义检索 22,930,375 笔裁判书，每日增量同步司法院公开资料
- allowed_citations 白名单与 citation check 针对引用捏造做核验
- CLI 零 LLM 依赖，仅依赖 httpx/typer/rich

## 适用场景

- 在 Claude 或 ChatGPT 中用自然语言检索台湾判决
- 撰写法律文书前核验引用字号是否存在且未被废弃
- 查询现行法条原文与行政函释效力状态

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L13: > **免費、免 API key，連接時登入Dr.Legal 帳號** 的台灣法律 MCP 伺服器：在 Claude、ChatGPT、Gemini CLI、Microsoft 365 Copilot、Codex、Cursor 加入
> L40: 提供六個工具：裁判檢索、裁判全文與審級關聯、附引用白名單的 bundle、現行法條查詢、行政函釋字號查詢、行政函釋語義檢索。

## 星数曲线

```mermaid
xychart-beta
    title "aa0101181514/tw-legal-rag 星数(近 16 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 346 --> 402
    line [350, 351, 353, 356, 357, 359, 361, 382, 387, 389, 390, 391, 392, 393, 397, 398]
```

2026-11-20 350 → 2026-12-19 398（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `39b9e9802fbe` · [字段定义](../../DATASET.md)*
