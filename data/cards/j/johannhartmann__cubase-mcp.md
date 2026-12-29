# johannhartmann/cubase-mcp

⭐ 13 · C++ · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/johannhartmann/cubase-mcp) · 个人维护

**运行在 Cubase Pro 16 内的 MCP server，让助手实时编辑音乐项目**

以 VST3 扩展形式加载进 Cubase Pro 16 的 MCP server，通过逆向工程获得的内部接口直接读写打开的项目：MIDI 音符、轨道、混音器、插入效果、自动化、速度/拍号、时间线编辑等约 50 个工具。支持渲染选区为音频供助手试听、变更分组与选择性回滚（基于 Cubase undo 或精确恢复调用）。提供 HTTP 与 stdio 两种传输，带菜单栏伴侣应用。需 macOS 15+ 的 Apple Silicon Mac 与 Cubase Pro 16；内部接口未文档化，随 Cubase 更新可能失效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 50 个工具覆盖音符、轨道、混音、插件、自动化与编曲编辑
- 渲染选区到音频供助手试听，支持 A/B 对比与响度分析
- 变更集（change sets）机制：命名分组、按人列出变更、选择性回滚
- 支持 MCP Streamable HTTP 与 stdio 两种传输及多协议版本

## 适用场景

- 在对话中让助手迭代改进编曲：改一段→渲染试听→对比→保留或回滚
- 让助手批量量化/人性化 MIDI 音符或对齐音频轨道节奏
- 让助手分析混音的响度、频段与立体声像并做调整
- 多人/多客户端编辑项目后按变更集撤销 AI 的改动

## 场景标签

 · 领域:音乐制作/AI 工具集成

## 证据(README 行号)

> L3: An MCP server that runs **inside Cubase Pro 16** and edits the open project
> L44: cubase-mcp is a VST3 plug-in that Cubase loads as an extension. It drives Cubase's own internal project and
> L37:  `claude mcp add --scope user --transport http cubase-mcp http://127.0.0.1:7720/mcp`.

## 星数曲线

```mermaid
xychart-beta
    title "johannhartmann/cubase-mcp 星数(近 8 点)"
    x-axis ["2026-12-17", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 3 --> 14
    line [4, 5, 6, 8, 9, 12, 13, 13]
```

2026-12-17 4 → 2026-12-29 13（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `6a0835e724db` · [字段定义](../../DATASET.md)*
