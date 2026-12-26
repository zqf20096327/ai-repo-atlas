# crow-hq/llm-wiki-v2

⭐ 367 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/crow-hq/llm-wiki-v2) · [官网](https://crowllmwiki.com/llm-wiki/) · 组织维护

**把文档与 agent 记忆变成可编辑的链接 Markdown 笔记 wiki 并引用作答**

Python 库（PyPI 包 llmwiki2），将文档与 agent 记忆整理为互相链接的 Markdown 笔记 wiki，用户可打开编辑每条笔记。关键机制：小分类器决定文件归类、合并与链接，LLM 只负责写笔记和答案；README 称较由 LLM 决策的模式每文档节省 63% LLM token。文档修订/撤销时建立更新弧，答案采用现行版本。自带 MCP 服务器（面向 Claude Code 与 Codex）、网页界面与 CLI，可接任意 provider 或用 Ollama 完全本地运行；崩溃时已确认写入落盘日志不丢失。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 小分类器做归档决策、LLM 只写作，每文档省 63% LLM token（自述测量）
- MCP 服务器接入 Claude Code 与 Codex，多 agent 共享一份记忆，remember 约 8ms 确认
- 支持任意 provider 或经 Ollama 全本地运行，无 key 数据不出机
- 文档修订/替换/撤销生成更新弧，答案引用现行版本笔记

## 适用场景

- 把公司/团队的合同、报告、手册建成可引用作答的知识库
- 给 Claude Code、Codex 或自建 agent 提供跨进程持久记忆
- 在本地无 API key 环境下管理个人文档与笔记
- 需要版本追踪的文档场景（修订、替代、撤销）

## 场景标签

`Agent 记忆` `知识库管理` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L7:  A small classifier decides where each thing goes and which note it merges into; the LLM only writes the notes and t
> L31: tune by changing the models, the folders or how many notes an answer reads. It comes with an MCP server for Claude 
> L59:  Company and professional brain The documents of a team, a firm or a practice become a wiki that cites them in ever

## 星数曲线

```mermaid
xychart-beta
    title "crow-hq/llm-wiki-v2 星数(近 18 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 326 --> 370
    line [329, 335, 341, 347, 350, 353, 354, 355, 356, 357, 360, 361, 362, 363, 364, 365, 366, 367]
```

2026-11-27 329 → 2026-12-26 367（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `bdd7d5d2dfe9` · [字段定义](../../DATASET.md)*
