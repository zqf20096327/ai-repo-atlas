# gtt116/enikk

⭐ 79 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/gtt116/enikk) · [官网](https://enikk.gaott.top/) · 个人维护 · 中文 README

**Windows 桌面 GUI 自动化 Agent：内置代理操作任意应用**

面向 Windows 的 Computer Use Agent，提供两种模式：Agent 模式由内置 agent 接收自然语言任务，通过读取截图、检测 UI 元素与推理选择鼠标键盘动作来操作目标应用，并复用已习得技能（自带 NIKKE、鸣潮技能包）；Service 模式作为桌面服务，通过 CLI 与 MCP 将窗口查找、截图、OCR/YOLO 识别、输入注入等工具暴露给 Codex、Claude Code 等外部 agent。支持 QQ bot 远程下发任务，代码 MIT 许可，声明仅用于学习研究。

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

- 内置 agent 模式：根据截图与元素检测自主执行 GUI 操作
- Service 模式经 CLI 与 MCP 向外部 agent 暴露桌面工具
- 集成 OmniParser YOLO 权重与 RapidOCR 中文识别引擎
- 提供 PowerShell 一键安装、Setup.exe 安装器与便携 ZIP

## 适用场景

- 用自然语言让 agent 自动操作 Windows 上的任意 GUI 应用
- 让 Codex / Claude Code 通过 MCP 直接操控本机窗口
- 通过手机 QQ bot 远程给家里电脑下发任务
- 复用或学习技能包实现重复操作的自动化

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Computer use for any Windows GUI app.**
> L11: - Agent mode runs tasks with Enikk’s built-in agent.
> L12: - Service mode exposes desktop tools to external agents and scripts through CLI and MCP.

## 星数曲线

```mermaid
xychart-beta
    title "gtt116/enikk 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-09", "2026-12-21"]
    y-axis "stars" 77 --> 80
    line [78, 79, 79]
```

2026-11-22 78 → 2026-12-21 79（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c925a3029f2b` · [字段定义](../../DATASET.md)*
