# cod3rx/fxDEV

⭐ 5 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/cod3rx/fxDEV) · 个人维护

**Windows 本地 AI 编程工作台：Agent 直接读写运行并修复项目**

基于 PyQt5 的桌面应用，把本地模型变成在项目内工作的编程 agent：提供文件读写、搜索、运行、headless 浏览器测试等工具，每轮读取报错并自动修复，结束后由 requirement 检查与 critic 评分。针对小型本地模型做了截断工具调用修复、大文件摘录、循环检测等适配；统一管理 Ollama 与 llama.cpp 后端（单模型列表、GPU 放置、一键安装）。所有改动有备份与撤销，仅限项目文件夹内操作。面向想在本地跑编程 agent 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 带 list_files/edit_file/run/browser 等工具，读 traceback 自动多轮修复
- 统一管理 Ollama + llama.cpp 后端：单模型列表、自动加载、GPU 放置
- 针对小模型的容错：修复截断工具调用、大文件摘录、循环检测
- 改动自动备份、git 快照、撤销计划，仅限项目文件夹内工作

## 适用场景

- 在本地 GPU 上让 agent 自动完成 Python/Web 项目的编码与修复
- 无头浏览器自动测试网页并修复控制台报错
- 夜间批量排队执行任务，逐个分支跑完出晨报

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L10:  fxDEV is a desktop app that turns a local language model into a programmer who works directly in your project :
> L45: 2. **Works in your folder** with real tools — `list_files`, `read_file`, `search`, `edit_file`, `write_file`, `appe
> L73: ### 🧠 Backends — Ollama + llama.cpp, managed for you

## 星数曲线

```mermaid
xychart-beta
    title "cod3rx/fxDEV 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-25"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-12 5 → 2026-12-25 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `a6a2c641b47e` · [字段定义](../../DATASET.md)*
