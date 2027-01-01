# aa0101181514/tw-legal-rag

⭐ 408 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/aa0101181514/tw-legal-rag) · [官网](https://dr-legal.com.tw) · 个人维护 · 中文 README

**律师/研究者接入 AI 检索台湾裁判与法条**

面向台湾法律场景的 MCP 服务器与命令行工具：后端为 Dr.Legal 建置的 2,297 万笔裁判语义检索服务，另涵盖现行法条、行政函释、劳动裁决与审级关联。AI 工具通过 MCP 端点（OAuth 登录、免 API key）直接调用六个检索工具；CLI 用 pip 安装，提供检索、打包 bundle 与引用白名单检查。本工具自身不调用任何 LLM、不生成法律意见，答案由用户自选的 AI 生成；使用需登录免费 Dr.Legal 账号。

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

- 语义检索 22,971,939 笔台湾裁判书，每日增量同步司法院公开资料
- 附引用白名单 allowed_citations 与 bundle 层级 citation check，针对字号真实但见解捏造的幻觉形态
- 判决随附 case_history 审级关联与废弃/撤销/驳回旗标
- 提供 Remote MCP、REST/OAuth、CLI 与 Claude Code Skill 四种接入方式

## 适用场景

- 用自然语言查找概念相近但用词不同的台湾判决
- 写法律意见前核验引用判决是否存在及是否已被上级审废弃
- 把检索结果打包成 bundle 喂给自己常用的 AI 工具并做引用检查

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L13: > **免費、免 API key，連接時登入Dr.Legal 帳號** 的台灣法律 MCP 伺服器：在 Claude、ChatGPT、Gemini CLI、Microsoft 365 Copilot、Codex、Cursor 加入
> L45: does **not** generate legal advice, does **not** call any LLM, and does **not**
> L52: 繁中：Taiwan Legal RAG CLI 是一個公開原始碼命令列工具,連接 Dr.Legal 法律偵探建置的 2,297 萬筆

## 星数曲线

```mermaid
xychart-beta
    title "aa0101181514/tw-legal-rag 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 357 --> 412
    line [361, 382, 387, 389, 390, 391, 392, 393, 397, 398, 399, 401, 402, 403, 404, 405, 406, 407, 408]
```

2026-12-03 361 → 2027-01-01 408（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e88fd47a4765` · [字段定义](../../DATASET.md)*
