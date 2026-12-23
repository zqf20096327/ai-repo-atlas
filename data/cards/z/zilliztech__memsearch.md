# zilliztech/memsearch

⭐ 3,100 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/zilliztech/memsearch) · [官网](https://zilliztech.github.io/memsearch/) · 组织维护

**为多种 AI 编码 agent 提供跨平台持久记忆层**

memsearch 是一个为 Claude Code、Codex、Antigravity、DeepSeek Harness、OpenClaw、OpenCode、Pi、WorkBuddy 等 AI 编码 agent 提供持久统一记忆层的工具：自动捕获对话并摘要为 Markdown 文件（作为唯一事实来源），用 Milvus 作为可重建的影子索引，支持三层渐进检索与稠密+BM25+RRF 混合搜索、SHA-256 去重、文件监视实时同步。agent 用户安装插件即用；开发者可用 CLI 与 Python API 构建自有 agent。嵌入默认用 ONNX 本地 bge-m3，无需 API key；另支持将重复工作流提炼为可安装的 agent 技能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套记忆跨 8 种 agent 平台共享，Markdown 为事实来源，Milvus 作可重建影子索引
- 3 层渐进检索（search→expand→transcript）+ 稠密/BM25/RRF 混合搜索
- ONNX 本地 bge-m3 嵌入无需 API key，Milvus Lite 默认零配置
- 将重复工作流提炼为可安装的 agent 技能（程序性记忆层）

## 适用场景

- 让多个编码 agent 共享同一份项目记忆与历史决策
- 找回之前会话中讨论过的配置、决策或调试过程
- 把重复执行的工作流沉淀为 agent 可复用的技能
- 团队用自托管 Milvus 实现多用户共享记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Cross-platform semantic memory for AI coding agents.
> L37: - 🌐 **All Platforms, One Memory** — memories flow across Claude Code, Codex, Antigravity, DeepSeek Harness, OpenCla
> L38: - 👥 **For Agent Users**, install a plugin and get persistent memory with zero effort; **for Agent Developers**, use

## 星数曲线

```mermaid
xychart-beta
    title "zilliztech/memsearch 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2905 --> 3117
    line [2922, 2930, 2939, 2946, 2953, 2961, 2968, 2971, 2978, 2988, 2998, 3004, 3007, 3016, 3026, 3035, 3042, 3045, 3050, 3057, 3064, 3078, 3080, 3087, 3090, 3096, 3100]
```

2026-11-24 2,922 → 2026-12-23 3,100（+178）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `49535202c954` · [字段定义](../../DATASET.md)*
