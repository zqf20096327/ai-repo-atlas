# rosasynthesiz/logic-pro-mcp

⭐ 11 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/rosasynthesiz/logic-pro-mcp) · [官网](https://rosasynthesiz.com/products/logic-pro-mcp) · 个人维护

**让 AI agent 在 macOS 上操控 Logic Pro 的 MCP 服务器**

运行在 macOS 本机的 MCP 服务器，把 Logic Pro 暴露为 12 个工具与 7 个资源，供 Claude Code、Claude Desktop、Cursor 等 MCP 客户端调用，覆盖走带、轨道、混音器、插件参数、响度测量、bounce/stems 导出与云交付。因 Apple 不提供 API，通过模拟 TouchOSC 控制界面、Mackie Control 虚拟 CoreMIDI、Accessibility、CGEvent 快捷键与 AppleScript 五类通道驱动 Logic 并回读状态。需要本机 Mac 运行，Linux 容器仅支持 schema 检查模式；需授予 Accessibility 与 Automation 权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 OSC/MCU/Accessibility/CGEvent/AppleScript 五条通道驱动 Logic Pro 并回读状态
- 12 个 MCP 工具与 7 个资源，写入结果返回 confirmed/uncertain/failed 状态
- 插件参数以 dB/Hz/% 真实单位读写，渲染音频可测 LUFS 与 true peak
- 附手势+语音控制流程：手控推子，语音命名目标，模型仅兜底

## 适用场景

- 用 Claude 或 Cursor 自然语言操作 Logic Pro 的走带、轨道与混音
- bounce 多格式音频并经 rclone 上传，返回分享链接
- AI 辅助调音与混音平衡（基于 LUFS/频谱测量）
- Logic 关闭状态下离线修改项目文件中的轨道命名

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: An MCP server that lets AI agents (Claude Code, Claude Desktop, Hermes, Cursor, any MCP client) drive **Logic Pro**
> L26: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "rosasynthesiz/logic-pro-mcp 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-19", "2026-12-23"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-14 10 → 2026-12-23 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `30f30833390b` · [字段定义](../../DATASET.md)*
