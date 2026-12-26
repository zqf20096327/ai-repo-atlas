# satyendra2013/mira-app

⭐ 3 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/satyendra2013/mira-app) · [官网](https://www.mira-app.dev) · 个人维护

**桌面端开源 agent 框架：双推理引擎、MCP 工具与评测，数据本地化**

基于 Electron 与 Python 的桌面应用（macOS/Windows/Linux），在所选模型外层提供 agent 执行框架：NAE 引擎规划任务并运行最多四个子代理，RLM 引擎本地编写并运行 Python 迭代验证。支持 Anthropic、OpenAI、AWS Bedrock、Ollama 四类模型接入且两引擎可分别配置；提供 MCP 服务器接入、技能（11 个内置人格）、工作流管道、Snowflake 等数据源看板、LLM 评测与 SQLite/DuckDB 本地存储。无遥测，凭据经系统密钥链加密。当前为开放 beta，构建未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- NAE/RLM 双推理引擎，可在设置中切换，每引擎独立配置模型
- 支持 MCP（stdio 与 Streamable HTTP/SSE）服务器全局或按会话接入
- 内置评测框架：LLM-judge、规则、相似度与指标评估器及 A/B 对比
- 本地存储会话与文档（SQLite/DuckDB），无遥测，凭据加密

## 适用场景

- 在桌面端用本地模型（Ollama）运行 agent 而不外传提示内容
- 搭建带人工审核步骤的多步工作流管道
- 对模型输出用 LLM-judge 与规则评估器做评测对比
- 连接 Snowflake/Databricks 等数据源生成看板与问答面板

## 场景标签

`Agent 框架` `模型评测` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L7: Two reasoning engines, MCP tools, skills, workflows, boards and evals — around the model you choose. Your data, cred
> L27: A language model on its own answers one prompt at a time. MIRA is the **harness** around it: it plans, runs code, c
> L31: |**Two engines**|**NAE** plans work, runs up to four sub-agents and reflects on each step. **RLM** writes Python, r

## 星数曲线

```mermaid
xychart-beta
    title "satyendra2013/mira-app 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f46379b848b9` · [字段定义](../../DATASET.md)*
