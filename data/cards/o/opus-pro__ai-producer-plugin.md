# opus-pro/ai-producer-plugin

⭐ 13 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/opus-pro/ai-producer-plugin) · [官网](https://producer.opus.pro) · 组织维护

**在 Claude Code/Codex/Cursor 中用 MCP 编辑口播视频的 OpusClip 插件**

OpusClip 官方发布的 MCP 插件，让 ChatGPT、Codex、Claude Code、Claude Cowork、Cursor、Antigravity 等 AI agent 客户端具备视频剪辑能力，覆盖剪切、字幕、动态图形与可编辑预览。剪辑技能以 skill 文件形式存放于 plugins/aip/skills/，运行需要具备本地文件与终端访问能力的主机，编辑写入 HTML 工作区后再发布。另提供 Mac/Windows 桌面应用，内嵌运行用户自己的 Claude Code 或 Codex。许可证为 MIT 并附第三方声明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP server（ai-producer）接入多种 AI agent 客户端
- 提供 aip / aip-composition / aip-reference-style 三个剪辑技能文件
- 支持复制参考视频的字幕、动态图形与转场风格
- 提供内置编辑器的 Mac/Windows 桌面应用

## 适用场景

- 在 Claude Code 或 Codex 中对话式剪辑口播视频
- 为视频自动生成字幕与动态图形
- 模仿参考视频的剪辑风格制作新视频

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7:  The official OpusClip plugin for editing videos in ChatGPT, Codex, Claude Code, Claude Cowork, Cursor, Antigravity,
> L25: The video editing skills live in `plugins/aip/skills/`. If you have access to MCP, please always read related skill
> L33: The plugin is `aip` from the `ai-producer-plugins` marketplace, and its MCP server is `ai-producer`. Codex and Clau

## 星数曲线

```mermaid
xychart-beta
    title "opus-pro/ai-producer-plugin 星数(近 7 点)"
    x-axis ["2026-10-18", "2026-10-23", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-27", "2026-12-28"]
    y-axis "stars" 4 --> 14
    line [5, 6, 10, 11, 12, 13, 13]
```

2026-10-18 5 → 2026-12-28 13（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `3d658716efba` · [字段定义](../../DATASET.md)*
