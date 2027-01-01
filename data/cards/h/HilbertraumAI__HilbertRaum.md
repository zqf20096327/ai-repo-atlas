# HilbertraumAI/HilbertRaum

⭐ 165 · TypeScript · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/HilbertraumAI/HilbertRaum) · [官网](https://hilbertraum.ai/) · 组织维护

**本地离线运行的私有 AI 工作区：聊天、文档问答与离线维基**

基于 Electron 的桌面应用，通过内置 llama.cpp 运行时加载 GGUF 模型，在无网络环境下提供聊天、文档问答（向量+关键词检索+重排序、带引用）、图像理解、Whisper 转写与 OCR、51 种语言翻译，并可挂载 ZIM 离线维基作为知识源。应用检测内存/显存并按表推荐模型；工作区加密、可整体存放于 USB 驱动器。当前为 v0.1.x，v0.2.0 计划支持自更新；提供 Releases 预构建包或源码构建两条路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 llama.cpp 运行时 + GGUF 模型目录（Qwen3/Gemma 等），按机器基准测试自动推荐模型
- 文档问答带引用，检索结合向量与关键词并支持按库/项目/文档范围限定
- 可选 ZIM 离线维基知识包（约 100 种语言的 Wikipedia/Wiktionary 等）
- 可选本地 OpenAI 兼容回环端点（127.0.0.1:4980/v1，默认关闭）

## 适用场景

- 完全离线环境下与本地模型对话并提问自己的文档
- 在无网络电脑上查阅离线 Wikipedia 并获得带引用的回答
- 把模型与加密工作区放在 USB 盘上在不同电脑间移动使用
- 本地转写音频、OCR 扫描件并翻译整份文档

## 场景标签

`聊天机器人` `文档问答` `RAG` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L15: **HilbertRaum is a private AI workspace that runs locally on your computer and can operate entirely offline.** Chat
> L26: - 📄 **Document Q&A with citations.** Import PDFs, Word files, or text, ask questions, and get
> L24: - 🧠 **Local models.** A `llama.cpp` runtime with GGUF models from a curated open-weight catalog

## 星数曲线

```mermaid
xychart-beta
    title "HilbertraumAI/HilbertRaum 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-22", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 158 --> 167
    line [159, 161, 162, 163, 164, 165, 166, 165, 165]
```

2026-12-03 159 → 2027-01-01 165（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d6b700d405a0` · [字段定义](../../DATASET.md)*
