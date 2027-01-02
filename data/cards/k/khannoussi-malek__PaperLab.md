# khannoussi-malek/PaperLab

⭐ 17 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/khannoussi-malek/PaperLab) · [官网](https://khannoussi-malek.github.io/PaperLab/) · 个人维护

**给研究人员的本地 PDF 阅读器：页锚定笔记+引用出处的 AI 问答**

运行在用户本机的科研阅读工具：导入 PDF 后做文本抽取、分块与索引，支持高亮与锚定页码位置的笔记；对单篇论文或整个工作区提问，AI 回答以 [C1] 等标记引用所用段落，点击可跳转到原文。AI 写的内容与用户笔记分开存储并标记 AI。聊天可选本地 Ollama 或自带 API key 的云服务；支持工作区导出导入、引用图谱、数据摘录绘图，并提供 MCP server 供外部客户端访问同一文献库。macOS 提供一行脚本安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 回答引用具体段落，点击定位到 PDF 原文位置
- 本地 Ollama 离线运行，或接入 Anthropic/OpenAI 兼容服务
- 笔记按页码与位置锚定，AI 内容与用户笔记分别标记存储
- 内置 MCP server，供外部客户端操作同一文献库

## 适用场景

- 离线阅读自己的论文库并做高亮笔记
- 对论文提问并核验回答的引用出处
- 多来源检索并一键导入论文（arXiv/Crossref 等）
- 把工作区打包发给导师或合作者阅读

## 场景标签

`科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L23: PaperLab is a research reading tool that runs on your own machine. You drop in PDFs, read them, highlight passages,
> L163: - Pick the model for each question from the chat panel: a local Ollama model, Anthropic with your own key, or any
> L166: - Answers cite the passages they use, like `[C1]`. Hover a citation to see its page and section, and click it to

## 星数曲线

```mermaid
xychart-beta
    title "khannoussi-malek/PaperLab 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-15", "2026-12-19", "2027-01-02"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-12-04 15 → 2027-01-02 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `eb385c5b4de6` · [字段定义](../../DATASET.md)*
