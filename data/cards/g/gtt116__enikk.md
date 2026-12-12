# gtt116/enikk

⭐ 79 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/gtt116/enikk) · [官网](https://enikk.gaott.top/) · 个人维护 · 中文 README

**Windows 电脑操作 Agent：自动操控任意桌面应用，可被 Codex/Claude Code 调用**

面向 Windows 桌面的 Computer Use Agent：通过截图捕获→YOLO 检测 UI 元素→OCR 读文本→LLM 决策→执行点击/输入的流程操控任意应用，内置 Agent 与桌面服务两种模式，后者通过 CLI 与 Skill 让 Codex / Claude Code 操作同一台 PC。每次任务后自动提取可复用技能存入持久记忆；多层感知（YOLO+OCR+VLM）减少对视觉模型的调用。提供 Windows 安装包、便携 ZIP 与源码构建，Web Dashboard 全程可视化。声明仅供学习研究，遵守法律与游戏服务条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多层感知系统（YOLO + OCR + VLM）降低 AI 调用成本
- 任务后自动提取可复用技能到持久记忆
- 通过 QQ 聊天远程下发任务到 PC 执行
- Web Dashboard 展示截图、检测元素、推理与动作

## 适用场景

- 让 Agent 自动操作 Windows 上的 GUI 应用完成重复任务
- 让 Codex / Claude Code 通过 CLI Skill 操控我的电脑
- 手机通过 QQ 远程给家里 PC 下发任务
- 点选式配置模型与 IM，无需写代码

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Open-source Windows Computer Use Agent that works for Any App (GUI or CLI) by Any Model (Vision or Text).**
> L11: Enikk is an AI agent that watches your screen, understands what it sees, and operates any desktop application — aut
> L13: Use the built-in agent from the dashboard, or keep Enikk running as a desktop service and let Codex / Claude Code o

## 星数曲线

```mermaid
xychart-beta
    title "gtt116/enikk 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-11-19", "2026-12-09", "2026-12-12"]
    y-axis "stars" 76 --> 80
    line [77, 78, 79, 79]
```

2026-11-13 77 → 2026-12-12 79（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `9e7d638cadd9` · [字段定义](../../DATASET.md)*
