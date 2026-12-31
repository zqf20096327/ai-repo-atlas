# oteomamo/SALT

⭐ 18 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/oteomamo/SALT) · 个人维护

**面向长上下文 LLM 的显著性感知文档压缩库**

SALT 将长文档压缩为固定大小的提示文本后再送入语言模型：先把各句关键词组织成 trie 建立主题映射（索引阶段一次构建、跨轮复用），再在 token 预算内按主题分支分配并挑选句子（选择阶段），以缓解单一主题占满预算的 theme collapse 问题。提供 salt（一次性压缩）、saltChat（交互聊天）、saltServe（常驻服务）、salt-mcp（MCP 服务器）四个命令。论文发表于 EMNLP 2026，论文所述旧选择器已默认替换为 coverage/CELF 选择器。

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

- 关键词 trie 主题映射一次构建、跨对话轮次复用
- coverage/CELF 选择器在预算内跨主题分配句子
- 提供聊天 REPL、常驻服务与 MCP 服务器四种命令行入口
- 可复现 EMNLP 2026 论文结果并附 LongBench 评测脚本

## 适用场景

- 发送长文档前压缩 prompt 以降低计算与等待时间
- 为多轮对话构建可复用的会话记忆
- 通过 MCP 为 Claude Code 等工具提供跨会话记忆
- 在 LongBench 数据集上评测长上下文压缩效果

## 场景标签

`模型评测` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: SALT shrinks a long document down to a fixed size before it is sent to a language
> L46: Two phases. **Indexing** reads the document once and builds a keyword trie - a
> L109: This also installs the four console commands: `salt` (one-shot compression,

## 星数曲线

```mermaid
xychart-beta
    title "oteomamo/SALT 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-02 18 → 2026-12-31 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `2d0270730b22` · [字段定义](../../DATASET.md)*
