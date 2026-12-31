# Valen-Team/open-skydive

⭐ 893 · JavaScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Valen-Team/open-skydive) · [官网](https://valen-team.github.io/open-skydive/) · 组织维护 · 中文 README

**开源跨平台语音/文本指挥的桌面 AI 操作助手**

基于 Electron 的桌面 AI 助手，用户以语音或文本下达指令，由视觉模型规划点击操作并在蓝色虚拟指针上逐步执行；支付、删除、终端命令等敏感步骤强制人工确认，Esc 可随时中断。内置 134 MB 中英文离线语音识别与本地 OCR，可选本地模型（Ollama/LM Studio）或云端 API key 接入，支持 Dual-Brain 双模型点击校验，并提供面向编码 agent 的本地 MCP 桥接。提供 DMG/EXE/DEB 安装包及浏览器在线试用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音/文本驱动桌面操作，蓝色虚拟指针预览目标并可随时 Esc 中断
- 内置 134 MB 中英文离线流式识别与本地 OCR，无需 API key 即可试用部分功能
- Dual-Brain 模式由 Valen-Decision 4B 独立校验点击意图与坐标
- 本地 MCP 桥接（Unix socket/命名管道）供 Claude Code、Codex 等编码 agent 接入

## 适用场景

- 用语音在多个应用间比价、填表、保存草稿
- 让 AI 高亮演示应用操作步骤而不代点（Guide only 模式）
- 本地读取并编辑 Excel/Word/PPT/PDF 文件副本
- 让编码 agent 通过 MCP 桥在受控区域内操作桌面

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3:  The interruptible open-source AI desktop assistant · macOS, Windows &amp; Linux
> L105: 2. **Connect any model.** Click **Connect your desktop** and choose ChatGPT/Codex, an API key, local Ollama/LM Stu
> L116: |**Dual brain (Valen 4B)**|Optional toggle in Execution mode|Unmarked screenshots and transcripts sent to hosted `

## 星数曲线

```mermaid
xychart-beta
    title "Valen-Team/open-skydive 星数(近 14 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 11 --> 973
    line [91, 273, 370, 418, 468, 557, 613, 670, 706, 737, 778, 803, 875, 893]
```

2026-12-17 91 → 2026-12-31 893（+802）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e09091da0ddc` · [字段定义](../../DATASET.md)*
