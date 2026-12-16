# kchimbodza/agentic-researcher

⭐ 3 · Python · MIT · 推送 2026-11-16 · [GitHub](https://github.com/kchimbodza/agentic-researcher) · 个人维护

**多智能体文献问答系统：每句引用经核验并可人工签核**

基于 LangGraph 的四步智能体流水线（规划→检索→核查→写作），通过 MCP 工具服务器对自有 PDF（硬件数据手册与论文）做混合检索，Critic 逐条验证引文确实出现在引用页面，去除无据声明；支持人工签核、审计日志、可打印报告与逐次运行的评测套件。模型路由支持 Claude、本地 Ollama（qwen2.5:7b）与 Azure OpenAI，可全程在笔记本上用本地模型运行；另含 LoRA 微调的声明核查模型（默认关闭）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规则式 Critic 逐句核验引文是否真实出现在引用页
- LangGraph 中断机制实现人工签核与部分答案确认
- 内置评测套件：准确率、安全攻击集（提示注入）、延迟与成本逐次记录
- 模型路由：Claude / 本地 Ollama / Azure OpenAI，含每次调用成本上限

## 适用场景

- 对硬件数据手册和研究论文做多步查证式提问
- 要求每条结论可回溯到 PDF 具体页面的文档问答
- 对聊天机器人编造数字敏感、需要审计日志的场景

## 场景标签

`多智能体` `RAG` `文档问答` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Answers you can verify.** AI agents plan, search and write; a critic checks every quote against its page; a person
> L6: A small team of agents (LangGraph) plans the lookups, searches the PDFs through an MCP tool server,
> L54: |**Skills shown**|LangGraph multi-agent workflow, MCP tool server, agent evals (accuracy, safety, latency, cost), g

## 星数曲线

```mermaid
xychart-beta
    title "kchimbodza/agentic-researcher 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-16"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-16 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `3f069b8411d4` · [字段定义](../../DATASET.md)*
