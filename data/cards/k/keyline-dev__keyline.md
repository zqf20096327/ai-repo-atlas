# keyline-dev/keyline

⭐ 10 · Rust · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/keyline-dev/keyline) · [官网](https://keyline.dev) · 组织维护

**面向 AI agent 的设计引擎 MCP 服务器：批量生成各尺寸图像与视频**

keyline 是一个以 MCP 协议接入 agent 客户端的本地设计渲染引擎：用户/agent 用 JSON 场景描述一次设计，keyline 按目标尺寸自适应布局并输出 PNG、JPEG、WebP、PDF、动图与 MP4/WebM 视频。单二进制 Rust 实现（基于 Skia），无 GUI、无 headless Chrome，官方称相对截图驱动的方案消耗更少 token。安装途径包括 Claude Code 插件、.mcpb、brew、deb、zip、Docker 与源码编译。视频输出依赖 ffmpeg，Linux GPU 渲染需 Vulkan 驱动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器形式，支持 Claude Code、Claude Desktop、Cursor、Codex、Gemini CLI 等本地 stdio 客户端
- 一次母版布局自适应多目标尺寸，渲染前返回测量级检查结果
- 无浏览器依赖，单个原生 Rust 二进制，输出确定性可复现
- 支持文本、图标（约 5,000 内置）、组件、模板、动效与视频合成，输出含尺寸上限控制

## 适用场景

- 让 Claude Code 等 agent 根据一段描述生成多个尺寸的社交帖与广告图
- 批量按数据行渲染模板化海报与横幅
- 在 GitHub Actions 中自动化渲染仓库中的场景文件

## 场景标签

`图像生成` `视频生成` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Design engine for AI agents: Canva for your agent.** keyline is a free MCP server for Claude Code, Claude Desktop
> L32: keyline-mcp is the missing piece: an agent-first design tool, with a design format and renderer built from the grou

## 星数曲线

```mermaid
xychart-beta
    title "keyline-dev/keyline 星数(近 7 点)"
    x-axis ["2026-10-18", "2026-10-22", "2026-10-31", "2026-11-06", "2026-11-08", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 11
    line [4, 5, 6, 5, 6, 10, 10]
```

2026-10-18 4 → 2027-01-02 10（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c4ca38a530e0` · [字段定义](../../DATASET.md)*
