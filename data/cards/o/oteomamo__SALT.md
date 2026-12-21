# oteomamo/SALT

⭐ 18 · Python · MIT · 推送 2026-11-10 · [GitHub](https://github.com/oteomamo/SALT) · 组织维护

**长文档压缩库：发送给 LLM 前保留高信息句子**

SALT 在文档送入语言模型前将其压缩到固定 token 预算：把句子关键词组织成词频排序的词典树，按主题分支分配预算再选取句子，缓解单句评分压缩中次要主题被挤出的问题（theme collapse）。索引阶段每文档构建一次，可在多轮对话中复用。提供 salt/saltChat/saltServe/salt-mcp 四个命令，含交互聊天、持久服务与 MCP 服务器模式；CPU 可运行压缩但较慢，评估依赖 CUDA 12.8 与 gated 模型授权。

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

- 词典树按主题分支分配 token 预算，避免 theme collapse
- 索引一次构建、跨对话轮次复用
- 四个控制台命令：一次性压缩、聊天 REPL、持久服务、MCP 服务器
- 支持 HF 后端与可选 vLLM 后端（前缀缓存）

## 适用场景

- 长文档问答前压缩 prompt 以降低计算与等待时间
- 多轮对话中把累积历史压缩进固定 token 预算的记忆块
- 复现 EMNLP 2026 论文的压缩与评测结果

## 场景标签

`文档问答` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L11: SALT shrinks a long document down to a fixed size before it is sent to a language
> L105: This also installs the four console commands: `salt` (one-shot compression,
> L165: `saltChat` is an interactive chat REPL where SALT is the conversation memory:

## 星数曲线

```mermaid
xychart-beta
    title "oteomamo/SALT 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-21"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-22 17 → 2026-12-21 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `4a9879baa72d` · [字段定义](../../DATASET.md)*
