# eat-pray-ai/yutu

⭐ 743 · Go · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/eat-pray-ai/yutu) · [官网](https://yutu.ifor.dev) · 个人维护 · 中文 README

**YouTube 自动化 CLI/MCP 服务器/AI Agent：批量管理视频与频道**

以单一 Go 二进制提供三种形态：终端 CLI、MCP 服务器与内置 Agent（Miffy），用于自动化 YouTube 工作流，包括上传与优化视频、管理评论、播放列表与频道品牌等。Agent 内置 YouTube 增长与 SEO 相关指令，可对 YouTube 内容执行增删改查。运行前提是配置 GCP 项目、启用 YouTube Data API v3 并完成 OAuth 桌面应用授权；OpenAI/Anthropic/WebUI 支持通过可选构建标签开启。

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

- CLI、MCP 服务器、Agent 三形态合一的 YouTube 自动化工具
- MCP 可一键配置到 claude、opencode、pi、codex 等 Agent
- 提供 youtube-automation 技能扩展 AI Agent 的 YouTube 领域知识
- 默认内置 Gemini 支持，OpenAI/Anthropic 经构建标签开启

## 适用场景

- 从终端批量管理我的视频、评论和播放列表
- 把 YouTube 操作接入我的 AI Agent 的 MCP 工具
- 让 Agent 按内置 SEO 策略帮我优化视频元数据

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L22: `yutu` is a CLI, MCP server, and AI Agent to automate YouTube workflows — from uploading and optimizing videos to m
> L148: `yutu` provides an Agent mode (Miffy) to automate YouTube workflows. The Agent can retrieve, create, update, and d
> L178: Before using `yutu` as an MCP server, make sure `yutu` is installed(see Installation section), and you have a vali

## 星数曲线

```mermaid
xychart-beta
    title "eat-pray-ai/yutu 星数(近 20 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 700 --> 748
    line [704, 716, 721, 722, 723, 726, 728, 730, 729, 730, 732, 736, 738, 739, 740, 741, 742, 744, 743, 743]
```

2026-11-07 704 → 2026-12-08 743（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d24fdf6be982` · [字段定义](../../DATASET.md)*
