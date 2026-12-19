# eat-pray-ai/yutu

⭐ 754 · Go · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/eat-pray-ai/yutu) · [官网](https://yutu.ifor.dev) · 个人维护 · 中文 README

**面向 YouTube 创作者的 CLI/MCP/AI Agent 自动化工具**

yutu 以 Go 编写，封装 YouTube Data/Analytics API，通过终端 CLI、MCP server 与内置 Agent（Miffy）三种形态自动执行上传、评论、播放列表、频道管理等操作，并提供可安装的技能扩展 AI Agent 的 YouTube 领域知识。使用需自备 Google Cloud OAuth 凭证；默认构建含 Gemini 支持，OpenAI/Anthropic/Web UI 需通过构建标签开启。提供 npm、Homebrew、winget、Docker、go install 及脚本等多种安装途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI、MCP server、AI Agent 三种形态操作 YouTube 内容
- MCP setup 命令一键为 claude、codex 等多个 AI Agent 配置
- 提供 youtube-automation 技能扩展 AI Agent 领域知识
- 支持 Gemini/OpenAI/Anthropic 多 provider 与自定义 baseUrl

## 适用场景

- 从命令行批量管理视频上传、评论和播放列表
- 把 YouTube 操作作为 MCP 工具接入自己的 AI Agent
- 让 Agent 按内置 SEO 策略优化频道内容运营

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
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 726 --> 756
    line [728, 730, 729, 730, 732, 736, 738, 739, 740, 741, 742, 744, 743, 746, 747, 748, 750, 753, 754]
```

2026-11-19 728 → 2026-12-19 754（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b98ce84f8bfb` · [字段定义](../../DATASET.md)*
