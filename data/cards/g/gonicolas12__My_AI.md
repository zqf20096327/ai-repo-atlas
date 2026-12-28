# gonicolas12/My_AI

⭐ 19 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/gonicolas12/My_AI) · [官网](https://github.com/gonicolas12/My_AI/releases/latest) · 个人维护

**本地离线桌面 AI 助手：对话/文档/图像/语音全在本机运行**

基于 Ollama 的桌面私有 AI 助手，聊天、代理、文档、图像与语音均在本机运行，对话、文件与记忆存储于本地（ChromaDB + SQLite）。提供 9 个专用代理与可视化工作流编辑器，支持 Word/PDF/Excel/PowerPoint 文档生成、本地文生图、双向语音、网络搜索引用、定时任务与移动端端到端加密中继访问。首次启动向导检测 RAM 与 GPU 后自动下载适配模型（2-9B 参数），支持 12 种语言界面与回答。Python 3.11-3.14 环境，源码方式运行。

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

- 9 个专用代理与 n8n 风格的可视化工作流画布（顺序/并行/DAG）
- 本地生成 Word/PDF/Excel/PowerPoint 并支持编辑附件且不改动原文件
- 首次启动按硬件自动选择并下载模型（2-9B 参数）
- SKILL.md 格式技能系统与 MCP 连接器

## 适用场景

- 在无网络或不便上传数据的环境下使用对话式 AI 助手
- 用自然语言生成本地办公文档与演示文稿
- 为本机代码项目做检索问答与代码调试
- 通过手机端到端加密中继远程访问家中电脑上的 AI

## 场景标签

`AI 助手` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L7: ### Your private AI assistant, running 100% on your computer
> L27: - 🔒 **Private by design.** The model runs on your PC through Ollama. Conversations, documents and memory are stored

## 星数曲线

```mermaid
xychart-beta
    title "gonicolas12/My_AI 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-27", "2026-12-28"]
    y-axis "stars" 12 --> 20
    line [13, 14, 15, 16, 17, 18, 19, 19]
```

2026-11-29 13 → 2026-12-28 19（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `d43dc0b47d4f` · [字段定义](../../DATASET.md)*
