# glowfin-dev/Glowfin

⭐ 48 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/glowfin-dev/Glowfin) · [官网](https://glowfin-dev.github.io/Glowfin/) · 组织维护

**本地 RAG 代码库问答工具：逐句给出 file:line 引文并核验**

面向开发者与代码库的本地检索问答引擎：将 checkout 的代码用 tree-sitter 解析为函数/类索引，四路检索（语义、关键词、定义名、精确文本）加本地重排，模型仅依据编号摘录作答，每句附 file:line 引文并由本地检查模型标注 verified/partial/not supported。除一次模型调用外全部本地运行，无需 GPU 或 PyTorch；支持 Ollama 完全离线，并能对比文档与代码漂移、经 GitHub Action 在 PR 中报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每句回答附 file:line 引文并由本地模型核验支持度
- 四路检索+本地重排，除模型调用外全部本地 CPU 运行
- glowfin drift 检测文档漂移，可经 GitHub Action 在 PR 评论
- 提供 MCP 服务器供 Claude Code、Cursor、VS Code 等调用

## 适用场景

- 接手新代码库时让 AI 给出带引文的导览
- 在 PR 中自动检查文档与代码是否脱节
- 让编码 agent 通过 MCP 检索和核验代码事实
- 用 Ollama 在完全离线环境下做代码问答

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: Ask about any repository and get answers taken only from its checked-out code,
> L34: - **Answers come from your checkout, not from memory.** Glowfin searches the code you have on disk,
> L97: 3. **Answer.** The language model writes from those numbered excerpts only, citing one for every

## 星数曲线

```mermaid
xychart-beta
    title "glowfin-dev/Glowfin 星数(近 6 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 29 --> 49
    line [30, 32, 34, 44, 47, 48]
```

2026-12-17 30 → 2026-12-24 48（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `8ab576ace869` · [字段定义](../../DATASET.md)*
