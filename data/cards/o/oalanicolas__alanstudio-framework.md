# oalanicolas/alanstudio-framework

⭐ 58 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/oalanicolas/alanstudio-framework) · [官网](https://games.alanicolas.com/framework) · 个人维护

**用 AI 对话创建与迭代游戏的轻量 harness（非游戏引擎）**

面向用 AI 开发游戏的 Python CLI harness（0.10），明确声明不是引擎、不单独发布、不测量趣味性。核心机制：通过 `game-dev` skill 让 agent（如 Claude Code）读取项目状态、补齐方向、实现一个可玩的切片并验证；CLI 提供 doctor/discover/next/start/guide/play/serve/note 等命令，输出 JSON 与下一步提示，按磁盘顺序列出游戏而不排序。要求 macOS/Linux、Python 3.10+，仅用标准库无依赖安装；测试用例另需 Node/npm，`doctor` 会检查 Python、Node、git、ffmpeg 等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话式工作流：一句想法经 agent 生成可玩的游戏切片
- discover 命令读取每个游戏的状态信号（九个最小领域、验证器、音频声明等）
- serve 管理后台服务器：记录 PID/端口/commit，自动重启并复用端口
- 仅标准库实现，Python 3.10+，无依赖安装

## 适用场景

- 用自然语言从想法直接起步一个新游戏项目
- 在已有多个游戏的实验室里检视各项目进度与缺口
- 启动/管理项目声明的开发服务器并记录游玩反馈

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Harness thin para criar, evoluir e produzir games com IA. Compartilha conceitos,
> L23: Com a skill `game-dev` disponível, descreva o que quer criar ou melhorar:
> L29: O agente consulta o projeto, resolve o que falta na direção, implementa o recorte

## 星数曲线

```mermaid
xychart-beta
    title "oalanicolas/alanstudio-framework 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-18", "2026-12-26"]
    y-axis "stars" 55 --> 59
    line [56, 57, 58, 58]
```

2026-11-27 56 → 2026-12-26 58（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 low · 依据 README sha `2df05af09554` · [字段定义](../../DATASET.md)*
