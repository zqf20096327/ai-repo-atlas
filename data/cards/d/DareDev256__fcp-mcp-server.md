# DareDev256/fcp-mcp-server

⭐ 194 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/DareDev256/fcp-mcp-server) · [官网](https://pypi.org/project/fcp-mcp-server/) · 个人维护 · 中文 README

**让 Claude 读写和编辑 Final Cut Pro 时间线的 MCP server**

通过 MCP 协议连接 Claude 与 Final Cut Pro 的服务器，读写 FCPXML，无需插件。提供 15 组工具、123 项操作：剪切、静音移除、标记、转写编辑、粗剪、跨 NLE 导出、推送至运行中的 FCP 等。每次写入有 sha256 日志且可撤销，生成采用报价-确认机制并设单次上限，含 195 项对抗输入安全测试。支持 Claude Code 插件安装，可选 librosa 节拍检测与本地 Whisper 转写扩展。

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

- 15 组工具、123 项时间线操作（读自 0.40.0 代码）
- 每次写入带 sha256 日志、可撤销，生成需 confirm 确认
- ui://fcp/timeline 视图内联渲染时间线，剪辑预览帧从源媒体读取
- 支持剪辑检测、角色、标记、转写编辑与 Frame.io 评论转标记

## 适用场景

- 用一句话让 Claude 剪掉访谈中的静音并添加章节标记
- 从素材片段生成粗剪并推送到 Final Cut Pro
- 检查每处剪辑的预览帧后再确认修改
- 在硬盘上按拍摄日检索视频和照片素材

## 场景标签

 · 领域:视频剪辑/开发者工具

## 证据(README 行号)

> L5: **Edit Final Cut Pro by talking to Claude, and watch the cut change.**
> L16: claude mcp add fcpxml -e FCP_PROJECTS_DIR=~/Movies -- uvx fcp-mcp-server
> L68: **Cut it.** 15 grouped tools, 123 operations: trims, splits, silence removal,

## 星数曲线

```mermaid
xychart-beta
    title "DareDev256/fcp-mcp-server 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 157 --> 197
    line [160, 161, 163, 166, 169, 174, 173, 175, 182, 184, 186, 185, 186, 187, 189, 190, 192, 194]
```

2026-11-25 160 → 2026-12-24 194（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `52b1a45b1553` · [字段定义](../../DATASET.md)*
