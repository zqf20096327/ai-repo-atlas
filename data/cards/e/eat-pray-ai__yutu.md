# eat-pray-ai/yutu

⭐ 744 · Go · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/eat-pray-ai/yutu) · [官网](https://yutu.ifor.dev) · 个人维护 · 中文 README

**面向 AI Agent 的 YouTube 工作流自动化 CLI/MCP server**

用 Go 编写的多形态 YouTube 自动化工具：既可作 CLI 在终端执行视频上传、评论/播放列表/频道管理，也可作 MCP server 接入 Claude 等客户端，并提供 Agent 模式（Miffy）自动执行 YouTube 内容增删改查，内置增长策略与 SEO 知识；另提供 Skill 包为 AI Agent 补充 YouTube 领域知识。前置要求 GCP 项目、启用 YouTube Data API v3 并完成 OAuth 桌面端认证。支持 npm、Homebrew、WinGet、Docker、go install、安装脚本等多种安装途径，附签名 attestation 校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI、MCP server、Agent 三种形态共享同一套 YouTube 操作能力
- MCP server 通过 yutu mcp setup 一条命令配置到多个 AI Agent
- 提供 youtube-automation Skill 包（npx skills add 安装）
- openai/anthropic/webui 支持通过 Go build tags 可选启用

## 适用场景

- 在终端或脚本中批量上传和管理 YouTube 视频
- 把 YouTube 操作作为 MCP 工具接入自己的 AI Agent
- 让 Agent 按内置 SEO 策略优化视频标题与元数据

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L22: `yutu` is a CLI, MCP server, and AI Agent to automate YouTube workflows — from uploading and optimizing videos to m
> L148: `yutu` provides an Agent mode (Miffy) to automate YouTube workflows. The Agent can retrieve, create, update, and d
> L178: Before using `yutu` as an MCP server, make sure `yutu` is installed(see Installation section), and you have a vali

## 星数曲线

```mermaid
xychart-beta
    title "eat-pray-ai/yutu 星数(近 19 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 700 --> 748
    line [712, 704, 716, 721, 722, 723, 726, 728, 730, 729, 730, 732, 736, 738, 739, 740, 741, 742, 744]
```

2026-11-01 712 → 2026-12-05 744（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `cdbce295da9a` · [字段定义](../../DATASET.md)*
