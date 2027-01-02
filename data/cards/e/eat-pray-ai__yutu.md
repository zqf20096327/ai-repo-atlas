# eat-pray-ai/yutu

⭐ 786 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/eat-pray-ai/yutu) · [官网](https://yutu.ifor.dev) · 个人维护 · 中文 README

**让 AI Agent 自动化 YouTube 工作流的 CLI 与 MCP 服务器**

用 Go 编写的工具，同时作为 CLI、MCP 服务器和 AI Agent 运行，自动化 YouTube 工作流：上传与优化视频、管理评论、播放列表和频道品牌。提供技能包向 AI Agent 扩展 YouTube 领域知识与 SEO 实践。需要 Google Cloud 账号与 YouTube Data API OAuth 凭据。默认构建含 Gemini 支持，OpenAI/Anthropic/Web UI 需通过可选构建标签编译。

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

- CLI、MCP 服务器与 AI Agent（Miffy）三种形态自动化 YouTube 操作
- 提供 SKILL.md 技能包，向 AI Agent 扩展 YouTube 领域知识与 SEO 实践
- npm/Docker/go install/Homebrew/winget/shell 脚本多种安装途径并提供签名证明验证

## 适用场景

- 用命令行批量上传和管理 YouTube 视频、播放列表与评论
- 把 yutu 作为 MCP 服务器接入 Claude 等 AI Agent 自动操作 YouTube
- 为 AI Agent 安装 YouTube 自动化技能包

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L22: `yutu` is a CLI, MCP server, and AI Agent to automate YouTube workflows — from uploading and optimizing videos to m
> L160: `yutu` provides an Agent mode (Miffy) to automate YouTube workflows. The Agent can retrieve, create, update, and d

## 星数曲线

```mermaid
xychart-beta
    title "eat-pray-ai/yutu 星数(近 21 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 738 --> 790
    line [742, 744, 743, 746, 747, 748, 750, 753, 754, 755, 757, 760, 765, 766, 767, 766, 770, 779, 784, 786, 786]
```

2026-12-04 742 → 2027-01-02 786（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `410c9384ded5` · [字段定义](../../DATASET.md)*
