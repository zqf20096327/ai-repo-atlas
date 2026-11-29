# PVRLabs/aibadger

⭐ 94 · Go · MIT · 推送 2026-11-23 · [GitHub](https://github.com/PVRLabs/aibadger) · [官网](https://pvrlabs.xyz/aibadger/) · 组织维护

**本地准备仓库上下文供 AI 聊天使用的 CLI 工具**

本地运行的仓库上下文桥接工具：用户输入目标后生成提示词，复制粘贴到任意 AI 聊天界面；AI 请求文件时再粘贴回 Badger，由其本地提取文件并构建第二个提示词，最终在本地审查并确认写入。提供 review 与 design 两种专用模式、badger map 生成的离线交互式 HTML 代码库地图，以及 handoff 和 badger-review 两个 agent 技能。以 Go 编写，通过 Homebrew 或 curl 脚本安装，另有 VS Code 配套扩展。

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

- Map→Extract→Review 三步粘贴工作流，上下文在本地准备
- 与任意 AI 聊天界面或本地模型配合使用，无需 API key
- badger map 生成交互式离线 HTML 代码库地图
- 提供 review/design 专用模式与 agent skills

## 适用场景

- 用现有 AI 聊天对 Git 改动做独立代码审查
- 向 AI 提问深度仓库或设计问题时只发送相关文件
- 在 AI 编码会话之间交接上下文
- 离线浏览仓库源码行分布地图

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: Badger is a local-first repository-context bridge for reviews, design questions, and coding-agent workflows. It prep
> L43: - **Universal compatibility** — Works with any AI chat interface or local model
> L50: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "PVRLabs/aibadger 星数(近 14 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-21", "2026-11-28", "2026-11-29"]
    y-axis "stars" 76 --> 95
    line [78, 77, 78, 79, 78, 79, 80, 83, 88, 89, 90, 91, 92, 94]
```

2026-10-27 78 → 2026-11-29 94（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `dfcef5e8b683` · [字段定义](../../DATASET.md)*
