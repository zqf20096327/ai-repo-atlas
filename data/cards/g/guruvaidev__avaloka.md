# guruvaidev/avaloka

⭐ 156 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/guruvaidev/avaloka) · [官网](https://www.avaloka.ai) · 组织维护

**分析数据集并训练模型的数据科学 AI Agent 团队**

Avaloka 是一组多 Agent 数据科学工具：用户用自然语言提问后，由 Planner、采样分析、Coder、Validator、执行、训练、可视化等角色协作完成分析，另有 Integrity、Evaluation、Claim verifier 三个校验 Agent 检查结果。每次运行输出报告、可复现代码与数据血缘记录。可在笔记本本地运行，也可部署到 Ray 集群或 Kubernetes；可完全离线使用本地模型，不需要 API key。提供 Open Source/Free/Professional/Enterprise 多个版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Agent 分工：规划、编码、验证、执行、训练、可视化，另有三个校验 Agent
- 生成的代码运行前经三重验证，摘要数字与实际计算结果比对
- 支持 CSV/TSV/Parquet/Excel/JSON/XML/ORC/Avro 及多种数据库与对象存储连接
- 模型可选 OpenRouter/OpenAI/Claude/Gemini/Groq 或本地 Ollama/vLLM

## 适用场景

- 用自然语言提问直接得到带代码与出处的数据分析结果
- 从数据训练模型并跟踪到 MLflow、部署推理服务
- 在本地离线环境处理敏感数据，不让提示词离开本机
- 在 Kubernetes/Ray 集群上分布式运行分析任务

## 场景标签

`多智能体` `数据分析` `微调` · 领域:Agent 开发

## 证据(README 行号)

> L10: **Ask a question about your data in plain language. A team of AI agents plans the
> L85: You ask in plain language. A small team of agents does the work, and each one
> L32: - **Your choice of model.** Claude, GPT, Gemini or a model on your own hardware.

## 星数曲线

```mermaid
xychart-beta
    title "guruvaidev/avaloka 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-17"]
    y-axis "stars" 141 --> 158
    line [142, 143, 147, 148, 149, 150, 149, 150, 149, 150, 156, 157, 157]
```

2026-11-18 142 → 2026-12-17 157（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `a6a417654454` · [字段定义](../../DATASET.md)*
