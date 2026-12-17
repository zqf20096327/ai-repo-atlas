# eat-pray-ai/yutu

⭐ 753 · Go · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/eat-pray-ai/yutu) · [官网](https://yutu.ifor.dev) · 个人维护 · 中文 README

**面向 YouTube 创作者的 CLI/MCP server/AI Agent 自动化工具**

yutu 以 CLI、MCP server 与 AI Agent（Miffy）三种形态自动执行 YouTube 工作流，覆盖视频上传、评论、播放列表、频道品牌管理，并提供可安装到 AI Agent 的技能包。运行前提是配置 GCP 项目并启用 YouTube Data API v3，完成 OAuth 桌面端凭据授权。Agent 模式默认构建含 Gemini，OpenAI/Anthropic/WebUI 通过 Go build tags 可选启用；支持 npm、Docker、Homebrew、WinGet、go install 与安装脚本等多种分发方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一工具提供 CLI、MCP server 与 Agent 模式三种形态
- 提供 youtube-automation 技能，向 AI Agent 注入 YouTube 领域知识与 SEO 实践
- yutu mcp setup 可为 claude/opencode 等多个 Agent 一次性配置凭据
- 安装产物附带加密签名的 attestation 验证

## 适用场景

- 从终端或 AI Agent 自动上传和管理 YouTube 视频
- 为 Claude 等 Agent 配置 YouTube 操作的 MCP 工具
- 批量管理评论、播放列表与字幕等频道内容

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L22: `yutu` is a CLI, MCP server, and AI Agent to automate YouTube workflows — from uploading and optimizing videos to m
> L148: `yutu` provides an Agent mode (Miffy) to automate YouTube workflows. The Agent can retrieve, create, update, and d

## 星数曲线

```mermaid
xychart-beta
    title "eat-pray-ai/yutu 星数(近 19 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 724 --> 752
    line [726, 728, 730, 729, 730, 732, 736, 738, 739, 740, 741, 742, 744, 743, 746, 747, 748, 750, 750]
```

2026-11-17 726 → 2026-12-17 750（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `685431e301af` · [字段定义](../../DATASET.md)*
