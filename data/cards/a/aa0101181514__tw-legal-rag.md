# aa0101181514/tw-legal-rag

⭐ 405 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/aa0101181514/tw-legal-rag) · [官网](https://dr-legal.com.tw) · 个人维护 · 中文 README

**台湾法律 MCP 服务器与 CLI：检索 2,296 万笔裁判与法条**

公开原始码命令列工具与托管 MCP 端点，连接 Dr.Legal 建置的台湾裁判语义检索服务，涵盖 2,296 万余笔裁判书、现行法规条文、行政函释与劳动裁决，支持自然语言语义检索、案号精确调卷、审级关联（case_history）与引用白名单。CLI 不呼叫 LLM，检索结果打包为 bundle 供用户自己的 AI 工具使用，并提供 bundle 层级的确定性引用检查。免费使用，连接时需登入 Dr.Legal 帐号。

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

- MCP 端点可直接接入 Claude、ChatGPT、Gemini CLI、Copilot、Cursor 等工具
- 2,296 万余笔裁判书的语义检索与案号精确调卷，附审级关联与废止标记
- allowed_citations 引用白名单与 bundle 层级 citation check，针对捏造字号的引用防護
- CLI 不呼叫 LLM，仅依赖 httpx/typer/rich

## 适用场景

- 为法律研究以自然语言检索相关判决与现行法条
- 在 Claude/ChatGPT 等 AI 工具中接入台湾法律检索并核验引用
- 引用前核验判决是否已被上级审废弃或函释是否已废止

## 场景标签

`语义搜索` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L13: > **免費、免 API key，連接時登入Dr.Legal 帳號** 的台灣法律 MCP 伺服器：在 Claude、ChatGPT、Gemini CLI、Microsoft 365 Copilot、Codex、Cursor 加入
> L45: does **not** generate legal advice, does **not** call any LLM, and does **not**
> L208: - 本 CLI **不內建判決庫**，也不暴露後端模型權重、向量索引或檢索管線細節；

## 星数曲线

```mermaid
xychart-beta
    title "aa0101181514/tw-legal-rag 星数(近 19 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 353 --> 409
    line [357, 359, 361, 382, 387, 389, 390, 391, 392, 393, 397, 398, 399, 401, 402, 403, 404, 405, 405]
```

2026-11-29 357 → 2026-12-28 405（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5aafdfe6eec0` · [字段定义](../../DATASET.md)*
