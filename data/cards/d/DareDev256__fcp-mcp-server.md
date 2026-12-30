# DareDev256/fcp-mcp-server

⭐ 202 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/DareDev256/fcp-mcp-server) · [官网](https://pypi.org/project/fcp-mcp-server/) · 个人维护 · 中文 README

**用 Claude 对话读写 Final Cut Pro 时间线的 MCP 服务器**

面向剪辑师的 MCP 服务器：读取和写入 FCPXML，无需插件即可连接 Claude 与 Final Cut Pro（10.4–12.4，macOS）。提供 15 组工具、124 种操作，涵盖剪切、静音移除、标记、多机位同步、字幕/转录编辑、跨 NLE 导出及推送到运行中的 Final Cut Pro。安全机制包括写操作日志与 sha256 校验、生成需 quote-then-confirm、沙箱写入，并支持 MCP Apps 内联预览时间线。需 macOS、Python 3.10+ 与 Final Cut Pro。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 组工具、124 种操作读写 FCPXML 时间线
- 每次写操作带 sha256 日志并可撤销，生成需确认后执行
- 多机位对齐、从转录/节拍添加标记、转录编辑与 SRT 导出
- MCP Apps 内联渲染时间线视图（ui://fcp/timeline）

## 适用场景

- 用一句话让 Claude 剪掉采访中的静音并加标记
- 从多个机位素材自动按说话人切换剪辑访谈
- 从转录稿生成章节标记和字幕并导出 SRT
- 生成粗剪并推送进 Final Cut Pro 继续手工调整

## 场景标签

 · 领域:视频剪辑工具/AI 工作流

## 证据(README 行号)

> L5: **Edit Final Cut Pro by talking to Claude, and watch the cut change.**
> L16: claude mcp add fcpxml -e FCP_PROJECTS_DIR=~/Movies -- uvx fcp-mcp-server
> L68: **Cut it.** 15 grouped tools, 124 operations: trims, splits, silence removal,

## 星数曲线

```mermaid
xychart-beta
    title "DareDev256/fcp-mcp-server 星数(近 20 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 160 --> 205
    line [163, 166, 169, 174, 173, 175, 182, 184, 186, 185, 186, 187, 189, 190, 192, 194, 195, 198, 199, 202]
```

2026-12-01 163 → 2026-12-30 202（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `502790fd5f60` · [字段定义](../../DATASET.md)*
