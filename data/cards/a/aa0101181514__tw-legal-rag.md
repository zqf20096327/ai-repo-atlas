# aa0101181514/tw-legal-rag

⭐ 387 · Python · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/aa0101181514/tw-legal-rag) · [官网](https://dr-legal.com.tw) · 个人维护 · 中文 README

**台湾法律 MCP 服务器与 CLI：供 AI 工具检索裁判书并核验引用**

由律师（Dr.Legal 创办人）维护的公开原始码 CLI 与 hosted MCP 服务器，连接其自建的 2,285 万笔台湾裁判语义检索后端；提供裁判检索、全文调阅、审级关联、现行法条、行政函释查询等六个工具。CLI 本身不调用 LLM、不生成法律意见，只负责检索并打包 bundle，附带 allowed_citations 白名单与 bundle 层级引用字串检查。免费使用，连接时需登入帐号或配置连线金钥，REST 自 2026-10-30 起需凭据。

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

- MCP 端点可接入 Claude、ChatGPT、Gemini CLI、Codex、Cursor 等 AI 工具
- 检索 22,846,886 笔台湾裁判书，附 case_history 审级关联与废弃旗标
- allowed_citations 引用白名单与零依赖字串级 citation check（pass/needs_review/fail）
- 现行法条精确查询与行政函释效力履历（已废止/停止适用/被取代追踪）

## 适用场景

- 用自然语言查找台湾判决并把检索结果喂给自己的 AI 工具
- 核验 AI 法律回答引用的判决字号是否在检索 bundle 内
- 引用法条前核验现行条文原文与修正日期
- 查询行政函释字号的现行效力状态

## 场景标签

`语义搜索` `RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L13: > **免費、免 API key，連接時登入法律偵探帳號** 的台灣法律 MCP 伺服器：在 Claude、ChatGPT、Gemini CLI、Microsoft 365 Copilot、Codex、Cursor 加入
> L45: does **not** generate legal advice, does **not** call any LLM, and does **not**
> L355: 這個 CLI 是接 TLR 檢索服務的方式之一。同一個後端 `tlr.dr-legal.com.tw` 也支援把判決

## 星数曲线

```mermaid
xychart-beta
    title "aa0101181514/tw-legal-rag 星数(近 16 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 328 --> 392
    line [342, 333, 344, 345, 346, 347, 348, 350, 351, 353, 356, 357, 359, 361, 382, 387]
```

2026-11-02 342 → 2026-12-05 387（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1691488b2693` · [字段定义](../../DATASET.md)*
