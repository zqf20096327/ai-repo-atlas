# x0doit/claude-codex-mcp

⭐ 9 · JavaScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/x0doit/claude-codex-mcp) · [官网](https://x0do.it) · 个人维护

**把 Claude 客户端接入 OpenAI Codex 生成图片/动图/复核的 MCP 服务器**

以 stdio MCP 服务器形式连接 Claude Code、Claude Desktop 等任意 MCP 客户端与本机 OpenAI Codex 桌面应用或 CLI：提供 image 工具生成/编辑栅格图并验证透明度，send/wait/read/chats 等工具与 Codex 对话、复核代码或委派任务。通过用户已登录的 ChatGPT 账号计费，无需 OpenAI API key。纯 Node.js 约 2000 行零依赖，要求 Node ≥18，Windows 为主力平台，macOS/Linux 自 1.2.0 支持。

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

- image 工具支持透明 PNG 验证、alpha 清理、裁剪与棋盘格预览
- GIF/APNG/WebP 动画生成，帧文件随图保留
- checked 模式由 Codex 自检图像文字并在出错时重新生成
- 零依赖纯 Node.js，支持 MCPb 一键安装与 npx 直接运行

## 适用场景

- 为正在写的网页/游戏项目生成配图、图标与透明素材
- 把角色图改成指定细节的编辑迭代
- 让 Codex 复核迁移方案或代码 diff 作为第二意见
- 在终端不经 Claude 直接调 CLI 生成图片或发问

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L6: An MCP server that connects **Claude** (Claude Code, Claude Desktop, any MCP client) to the **OpenAI Codex desktop a
> L52: - 📦 **Zero dependencies** — plain Node.js, ~2 000 lines, no `npm install` required.
> L181: |`image`|Generate or edit a raster image. Modes: `checked` (default — inspect and fix real faults) or `direct` (fa

## 星数曲线

```mermaid
xychart-beta
    title "x0doit/claude-codex-mcp 星数(近 6 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4 --> 10
    line [5, 6, 7, 8, 9, 9]
```

2026-12-19 5 → 2026-12-26 9（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bd3aa0417a9d` · [字段定义](../../DATASET.md)*
