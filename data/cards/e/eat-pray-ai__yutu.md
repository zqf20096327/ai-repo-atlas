# eat-pray-ai/yutu

⭐ 766 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/eat-pray-ai/yutu) · [官网](https://yutu.ifor.dev) · 个人维护 · 中文 README

**CLI+MCP server+AI Agent，自动化 YouTube 运营流程**

yutu 以 Go 编写，提供三种形态：终端 CLI、MCP server、内置 Agent（Miffy），用于自动化 YouTube 工作流，覆盖视频上传、评论/播放列表/频道品牌管理，并内置增长策略与 SEO 相关指令。需先配置 GCP 项目与 OAuth 凭据（YouTube Data API v3 必需），默认读取 ~/.config/yutu 下的 client_secret.json 与 token。默认构建含 Gemini 支持，openai/anthropic/webui 需通过 go build tags 开启；可通过 GitHub Actions 与 skill（SKILL.md）供其他 AI Agent 调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI、MCP server、AI Agent 三种形态共用一套 YouTube 自动化能力
- 提供 MCP setup 命令一键接入 claude、opencode、codex 等 AI Agent 客户端
- 提供 youtube-automation skill 扩展 AI Agent 的 YouTube 领域操作
- 支持 GitHub Actions 两种工作流（通用与视频上传）

## 适用场景

- 从命令行上传、管理 YouTube 视频与播放列表
- 把 YouTube 操作作为 MCP 工具接入 Claude 等 Agent 客户端
- 用 GitHub Actions 自动化视频上传流程

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L22: `yutu` is a CLI, MCP server, and AI Agent to automate YouTube workflows — from uploading and optimizing videos to m
> L159: `yutu` provides an Agent mode (Miffy) to automate YouTube workflows. The Agent can retrieve, create, update, and d

## 星数曲线

```mermaid
xychart-beta
    title "eat-pray-ai/yutu 星数(近 20 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 733 --> 769
    line [736, 738, 739, 740, 741, 742, 744, 743, 746, 747, 748, 750, 753, 754, 755, 757, 760, 765, 766, 766]
```

2026-11-26 736 → 2026-12-25 766（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `372b97d363e4` · [字段定义](../../DATASET.md)*
