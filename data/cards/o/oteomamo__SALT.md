# oteomamo/SALT

⭐ 18 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/oteomamo/SALT) · 个人维护

**给开发者提供长上下文压缩的显著性感知词汇树库**

SALT 在文档送入语言模型前将其压缩为固定规模的纯文本提示：先用词汇树（trie）组织句子关键词、建立可复用的主题图，再按主题分支分摊 token 预算选取句子，避免紧预算下主题吞占全部预算的 theme collapse 问题。提供 salt（一次性压缩）、saltChat（对话记忆 REPL）、saltServe（持久服务）与 salt-mcp（MCP 服务器）四个命令。支持 vLLM 与 Hugging Face 两种后端，无 GPU 时可回退 CPU 运行。EMNLP 2026 主会论文的配套实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按主题分支分摊压缩预算，缓解 theme collapse
- 主题索引每文档构建一次，可跨对话轮次复用
- 提供 CLI 压缩、对话 REPL、持久服务与 MCP 服务器四种入口
- 支持 vLLM/HF 双后端，无 GPU 时可切 CPU

## 适用场景

- 长文档送入语言模型前压缩到 token 预算内
- 多轮对话中维护固定大小的会话记忆
- 复现论文中 LongBench 数据集的压缩评测

## 场景标签

`RAG` `Agent 记忆` `文档解析` · 领域:Agent 开发

## 证据(README 行号)

> L11: SALT shrinks a long document down to a fixed size before it is sent to a language
> L107: This also installs the four console commands: `salt` (one-shot compression,
> L172: `saltChat` is an interactive chat REPL where SALT is the conversation memory:

## 星数曲线

```mermaid
xychart-beta
    title "oteomamo/SALT 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-26 18 → 2026-12-25 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0ac2b8a8a3f9` · [字段定义](../../DATASET.md)*
