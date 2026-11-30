# PVRLabs/aibadger

⭐ 94 · Go · MIT · 推送 2026-11-28 · [GitHub](https://github.com/PVRLabs/aibadger) · [官网](https://pvrlabs.xyz/aibadger/) · 组织维护

**为开发者把仓库聚焦上下文交给任意 AI 聊天的本地 CLI 工具**

本地优先的仓库上下文桥：按 Map→Extract→Review/Apply 三步流程，在本地为 AI 聊天构建聚焦提示词，用户复制粘贴到任意 AI 聊天（Claude、ChatGPT、Grok 等），AI 回复再粘回 Badger 审阅并确认写入。全流程本地处理，无自动上传、无 API key、无遥测。用 Go 编写，提供 review/design 专用模式、离线 HTML 代码地图、VS Code 伴侣扩展与 agent 技能。通过 Homebrew 或 curl 脚本安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地构建聚焦上下文，不自动上传，无需 API key
- 兼容任意 AI 聊天界面或本地模型
- review 与 design 专用模式及 badger map 离线代码地图
- 提供 VS Code 扩展、handoff/badger-review agent 技能

## 适用场景

- 把 Git 改动交给 AI 聊天做独立评审
- 对仓库提设计/代码问题时只发送相关文件
- 为编码 agent 准备紧凑的仓库上下文

## 场景标签

`代码审查` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: # AI Badger — Local AI Coding Context Tool
> L7: Badger is a local-first repository-context bridge for reviews, design questions, and coding-agent workflows. It prep
> L46: - **Precise & lightweight** — Built in Go, fast, minimal overhead

## 星数曲线

```mermaid
xychart-beta
    title "PVRLabs/aibadger 星数(近 14 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-21", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 76 --> 95
    line [77, 78, 79, 78, 79, 80, 83, 88, 89, 90, 91, 92, 94, 94]
```

2026-10-28 77 → 2026-11-30 94（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `3571168f67fd` · [字段定义](../../DATASET.md)*
