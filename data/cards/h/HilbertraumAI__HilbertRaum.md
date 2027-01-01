# HilbertraumAI/HilbertRaum

⭐ 165 · TypeScript · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/HilbertraumAI/HilbertRaum) · [官网](https://hilbertraum.ai/) · 组织维护

**全离线的本地 AI 工作区：对话、文档问答与离线维基**

基于 Electron/React/TypeScript 的桌面应用，提供本地聊天、PDF/Word/文本导入的带引用文档问答（向量+关键词检索+重排序）、离线维基知识包（ZIM 归档，需 kiwix-tools）、视觉模型识图、Whisper 音频转录与 OCR、本地翻译侧车及证据审查导出。AI 引擎为 llama.cpp 运行时加 GGUF 模型，应用会基准测试机器并推荐模型。无云端回退、无遥测，工作区可加密并放在 USB 盘上移动。提供 Windows/macOS/Linux 预编译包及源码构建方式。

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

- llama.cpp 运行时 + 精选 GGUF 模型目录，自动基准测试并推荐模型
- 文档问答结合向量与关键词检索并附引用，可限定范围
- ZIM 归档作为离线维基/词典知识包并参与检索引用
- 可选本地 OpenAI 兼容回环 API（默认关闭，仅暴露 completions）

## 适用场景

- 在无网络环境下与本地模型对话并查询私有文档
- 用离线维基知识包配合个人文档做引用式问答
- 把模型与加密工作区装进 USB 盘在多台机器间移动
- 转录音频、识别扫描页并做文档翻译与结构化提取

## 场景标签

`文档问答` `聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L15: **HilbertRaum is a private AI workspace that runs locally on your computer and can operate entirely offline.** Chat
> L24: - 🧠 **Local models.** A `llama.cpp` runtime with GGUF models from a curated open-weight catalog
> L26: - 📄 **Document Q&A with citations.** Import PDFs, Word files, or text, ask questions, and get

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `9e1daa1351bd` · [字段定义](../../DATASET.md)*
