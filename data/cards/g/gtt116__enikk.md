# gtt116/enikk

⭐ 79 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/gtt116/enikk) · [官网](https://enikk.gaott.top/) · 个人维护 · 中文 README

**Windows GUI 计算机操作 Agent，可自跑任务或供外部 Agent 调用**

面向 Windows GUI 应用的计算机使用工具，提供两种模式：Agent 模式由内置 agent 接收用户描述的任务，基于窗口截图、元素检测与 OCR 选择动作执行；Service 模式以桌面服务形式暴露 CLI 与 MCP 接口，使 Codex、Claude Code 等外部 agent 能查找窗口、捕获屏幕、识别文本与 UI 元素并注入鼠标键盘输入。UI 元素检测使用 OmniParser 的 YOLO 权重，中文 OCR 使用 RapidOCR。提供 Windows 安装包、便携 ZIP 与源码构建，README 声明仅供学习研究用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 模式：配置模型后用自然语言描述任务，自动操作目标窗口
- Service 模式：通过 CLI 与 MCP 向外部 agent 暴露窗口查找、屏幕捕获、OCR/元素识别与输入注入工具
- 支持复用此前任务学到的技能，并附 Claude Code/Codex 的 Skill 安装流程
- 可连接 QQ bot 从手机远程下发任务

## 适用场景

- 让 agent 自动操作 Windows 上任意 GUI 应用的重复性流程
- 把 Claude Code/Codex 接入本地电脑执行桌面操作任务
- 通过 QQ bot 在手机上给家中电脑下发任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: - Agent mode runs tasks with Enikk’s built-in agent.
> L12: - Service mode exposes desktop tools to external agents and scripts through CLI and MCP.
> L88: Keep Enikk running so an external agent or script can find and capture windows, recognize text and UI elements, and

## 星数曲线

```mermaid
xychart-beta
    title "gtt116/enikk 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-12-09", "2026-12-17"]
    y-axis "stars" 76 --> 80
    line [77, 78, 79, 79]
```

2026-11-18 77 → 2026-12-17 79（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `f4947c4ba249` · [字段定义](../../DATASET.md)*
