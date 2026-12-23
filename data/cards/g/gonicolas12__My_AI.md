# gonicolas12/My_AI

⭐ 18 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/gonicolas12/My_AI) · [官网](https://github.com/gonicolas12/My_AI/releases/latest) · 个人维护

**面向桌面用户的本地离线 AI 助手，基于 Ollama 运行**

基于 Ollama 的桌面 AI 助手，模型在用户电脑上运行，对话、文档与记忆数据存储于本地（ChromaDB + SQLite）。提供 12 种语言界面，功能包括推理与带引用的网络搜索、9 个专用 agent 与可视化工作流编辑器、Word/PDF/Excel/PowerPoint 文档生成、本地图像生成（自动安装便携版 ComfyUI）、双向语音输入输出、MCP 连接器、VS Code 扩展及端到端加密的手机远程访问。首次启动向导检测 RAM 与 GPU 后下载适配模型（2-9B 参数）。安装需 Python 3.11-3.14 与 Ollama，通过 git clone 源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型与数据全部本地运行与存储，除网络搜索和手机访问外可离线使用
- 9 个专用 agent（代码/搜索/分析/安全等）与可视化工作流画布（支持并行与 DAG 执行）
- 文档生成（docx/pdf/pptx/xlsx）与本地图像生成（ComfyUI 自动安装）
- 首次启动向导检测 RAM/GPU 自动推荐并下载模型

## 适用场景

- 在普通硬件上离线运行私人 AI 助手，数据不出本机
- 通过自然语言生成和编辑 Office 文档、PDF
- 用可视化工作流编排多个 agent 完成复杂任务
- 从手机或 VS Code 远程访问家中电脑上的模型

## 场景标签

`AI 助手` `工作流自动化` `图像生成` · 领域:效率与自动化

## 证据(README 行号)

> L7: ### Your private AI assistant, running 100% on your computer
> L27: - 🔒 **Private by design.** The model runs on your PC through Ollama. Conversations, documents and memory are stored
> L31: - 🪶 **Made for ordinary hardware.** On first launch, the setup wizard detects your RAM and GPU, then downloads the 

## 星数曲线

```mermaid
xychart-beta
    title "gonicolas12/My_AI 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-23"]
    y-axis "stars" 12 --> 19
    line [13, 14, 15, 16, 17, 18, 18]
```

2026-11-24 13 → 2026-12-23 18（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c2ed58e3d0cf` · [字段定义](../../DATASET.md)*
