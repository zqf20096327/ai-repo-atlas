# amirmohammaddowlatkhah-eng/DevRoom

⭐ 3 · Python · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/amirmohammaddowlatkhah-eng/DevRoom) · [官网](https://github.com/amirmohammaddowlatkhah-eng/DevRoom/releases/latest) · 个人维护

**面向 Python 开发者的本地离线 AI IDE，含局域网协作**

基于 PySide6 的 Windows 桌面 Python IDE，内置 llama.cpp 的 llama-server 运行时，在本地 CPU/Vulkan/CUDA 后端运行用户自备的 GGUF 模型，无需云端账号与 API key。提供代码编辑、Jedi 代码智能、调试、终端，以及可读写文件、执行命令、搜索代码与网页的自主 Agent；另含 CRDT 局域网协作（聊天/音视频）、Kanban 项目管理和从 GitHub Releases 静默自更新（SHA-256 校验）。模型文件不随安装包分发，需用户自行提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 llama.cpp 运行时，硬件检测并自动调优加载参数（上下文、GPU 层数、线程等）
- Agent 工具循环：文件读写、shell、代码、代码搜索与 DuckDuckGo 网页搜索
- 局域网团队协作：pycrdt 文档同步、聊天、语音/视频面板
- 静默自更新：仅从本仓库 Releases 拉取，经 SHA-256 校验后用户级安装

## 适用场景

- 在无网络/离线环境下用本地模型辅助编写 Python 代码
- 团队在局域网内多人实时协作编辑同一项目
- 让 Agent 读写文件并执行命令完成代码任务
- 用 Kanban 面板管理多个项目的任务进度

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L30: **DevRoom** is a desktop **Python IDE** where the AI lives on *your* machine. No cloud account, no API key, no data
> L34: - a fast Python editor with completion, terminal and debugging,
> L36: - an **autonomous agent** that can read/write files, run commands, search your code and search the web,

## 星数曲线

```mermaid
xychart-beta
    title "amirmohammaddowlatkhah-eng/DevRoom 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 low · 依据 README sha `163f06bda4e7` · [字段定义](../../DATASET.md)*
