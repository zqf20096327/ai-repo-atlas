# HiveForensics-AI/knolo-core

⭐ 213 · JavaScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/HiveForensics-AI/knolo-core) · [官网](https://knolo.org) · 组织维护

**让 AI agent 之间共享知识的框架：打包、验证、挂载知识库**

Knolo 提供将知识库打包为可移植、可验证的 Knowledge Image 的框架：以 digest 固定镜像、通过 MCP 本地挂载、查询返回 receipt id 与 state root 供完整性核对。V6 加入 KAR（按声明计划检索最小证据集）与 Committed Evidence Graph，并提供 `knolo ask`、receipt 导出/校验等 CLI 命令。框架本身不调用模型、不运行 agent，模型与推理由宿主应用持有；支持 V1–V4 旧制品读取与确定性迁移。通过 npm 发布多个子包（core/cli/mcp/tools 等），提供 LangChain、LlamaIndex、Python、ICP 等集成路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Knowledge Image：自包含知识容器，支持 digest 固定、本地挂载与 fail-closed 校验
- KAR：按声明计划做确定性最小证据集检索，评估可重放
- receipt/state root 机制留存查询凭证与证据身份，支持 V4→V5 确定性迁移
- 提供 @knolo/mcp、@knolo/semantic-ollama、LangChain/LlamaIndex 集成包

## 适用场景

- 多个 agent 之间以可验证文件形式共享知识库
- 需要可审计、可重放检索过程的知识型 agent 应用
- 把绑定在单一应用内的知识库迁移为可携带制品

## 场景标签

`RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Knolo is the open framework AI agents use to share knowledge with one
> L11: agent checks the mounted image against its pin. Knolo does not call a
> L42: Knolo provides a neutral substrate for that layer:

## 星数曲线

```mermaid
xychart-beta
    title "HiveForensics-AI/knolo-core 星数(近 19 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 31 --> 229
    line [108, 109, 51, 47, 151, 153, 151, 152, 150, 165, 170, 176, 186, 187, 193, 199, 204, 203, 213]
```

2026-11-17 108 → 2026-12-16 213（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `5a7554ac888b` · [字段定义](../../DATASET.md)*
