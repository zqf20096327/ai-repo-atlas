# aa0101181514/tw-legal-rag

⭐ 392 · Python · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/aa0101181514/tw-legal-rag) · [官网](https://dr-legal.com.tw) · 个人维护 · 中文 README

**台湾法律检索 MCP 服务器与 CLI：为 AI 工具提供裁判书与法条检索**

提供 hosted MCP 端点与公开源码 CLI（twlegalrag）两种接入方式，连接 Dr.Legal 的 2,291 万笔台湾裁判语义检索后端，另覆盖现行法条、行政函释与劳动裁决。提供六个 MCP 工具：裁判检索、全文调阅、带引用白名单的 bundle、法条查询、函释字号查询与语义检索。CLI 本身不呼叫 LLM、不生成法律意见；bundle 附 allowed_citations 白名单与验证指示，check 子命令做 bundle 层级引用字串核验。免费使用但连接需登入 Dr.Legal 帐号，2026-10-30 起 REST 需带凭据。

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
- 2,291 万笔裁判书语义检索＋词汇精确检索＋案号精确调卷
- bundle 附 allowed_citations 白名单与 verification_instructions 引用防护机制
- citation check 为零依赖纯函式的确定性字串检查，回 pass/needs_review/fail

## 适用场景

- 在 Claude 或 ChatGPT 中用自然语言检索台湾判决与法条
- 让 AI 回答法律问题时只引用已核验的判决 bundle
- 查询行政函释的效力状态与审级关联后再引用

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L13: > **免費、免 API key，連接時登入Dr.Legal 帳號** 的台灣法律 MCP 伺服器：在 Claude、ChatGPT、Gemini CLI、Microsoft 365 Copilot、Codex、Cursor 加入
> L40: 提供六個工具：裁判檢索、裁判全文與審級關聯、附引用白名單的 bundle、現行法條查詢、行政函釋字號查詢、行政函釋語義檢索。
> L240: **不做**：本工具**不呼叫任何 LLM、不生成法律意見、不背書**任何模型輸出。答案要由

## 星数曲线

```mermaid
xychart-beta
    title "aa0101181514/tw-legal-rag 星数(近 16 点)"
    x-axis ["2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15"]
    y-axis "stars" 343 --> 396
    line [347, 348, 350, 351, 353, 356, 357, 359, 361, 382, 387, 389, 390, 391, 392, 392]
```

2026-11-16 347 → 2026-12-15 392（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `f8afa0061f08` · [字段定义](../../DATASET.md)*
