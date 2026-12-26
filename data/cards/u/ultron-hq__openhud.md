# ultron-hq/openhud

⭐ 11 · Rust · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/ultron-hq/openhud) · [官网](https://openhud.ai) · 组织维护

**给 AI agent 提供屏幕查看与键鼠控制能力的桌面工具**

OpenHUD 通过 MCP 服务器让 Claude Code、Codex、Cursor 等任意 agent 看到屏幕并执行点击、滚动与输入，采用截图-动作-复查的循环。安装时自动发现并连接本机 agent、合并写入配置并备份，提供 /openhud、/openhud-teach、/openhud-post 三个技能。安全机制包括 kill switch、只读模式、速率限制、无 shell 工具与本地动作日志（不记录键入文本）。提供 macOS/Windows/Linux 安装包，可用 Rust 1.85+ 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器向任意 agent 提供屏幕查看、点击、滚动与输入能力
- 安装时自动发现并连接 Claude Code、Codex、Cursor、VS Code、Windsurf、Claude Desktop、Gemini CLI
- 三个技能：代办表单、高亮教学、用本机浏览器发帖
- kill switch、只读模式、速率限制、WebAssembly 沙箱等安全机制

## 适用场景

- 让 agent 代为填写无 API 的表单和设置
- 让 agent 在按钮上高亮标注、指导自己动手操作应用
- 用已登录浏览器自动发布社媒内容
- 需要随时停止 agent 桌面控制的安全场景

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L66: and keyboard: an MCP server that lets any agent see the screen,
> L74:  Claude Desktop and Gemini CLI**. It merges into their configs and never replaces another

## 星数曲线

```mermaid
xychart-beta
    title "ultron-hq/openhud 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-09", "2026-12-20", "2026-12-26"]
    y-axis "stars" 2 --> 12
    line [3, 5, 9, 10, 11, 11]
```

2026-11-29 3 → 2026-12-26 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7767e07f377f` · [字段定义](../../DATASET.md)*
