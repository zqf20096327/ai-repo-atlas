# HiveForensics-AI/knolo-core

⭐ 1,167 · JavaScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/HiveForensics-AI/knolo-core) · [官网](https://knolo.org) · 组织维护

**AI agent 间共享知识的可验证 Knowledge Image 框架**

Knolo 提供一个供 AI agent 相互共享知识的框架：将知识打包为可移植、可验证的 Knowledge Image，按 digest 固定，通过 MCP 在本地挂载，并输出查询回执与状态根作为完整性检查。核心机制包括 V6 KAR 最小证据集检索、Committed Evidence Graph、确定性 CBOR 编码与 SHA-256 根、V1–V4 工件迁移路径。Knolo 本身不调用模型、不运行 agent，模型推理由宿主应用负责。发布形态为 npm 包族（core/cli/mcp/tools 等）及 Rust、Python 实现。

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

- Knowledge Image 可按 digest 固定并本地挂载，查询返回回执与 state root
- KAR 在声明计划下检索最小证据集，评估可重放
- V1–V4 工件保持可读，可确定性迁移至 V5 image
- 提供 MCP server、CLI 与 Rust/Python 验证实现

## 适用场景

- 让一个 agent 打包知识、另一个 agent 挂载并验证使用
- 对 agent 检索到的证据做可追溯与可重放的审计
- 在不依赖向量数据库的本地环境下管理知识库

## 场景标签

`多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Knolo is the open framework AI agents use to share knowledge with one
> L13: agent checks the mounted image against its pin. Knolo does not call a
> L65: Knolo does not try to be another model provider or another chat application. It is the knowledge and runtime founda

## 星数曲线

```mermaid
xychart-beta
    title "HiveForensics-AI/knolo-core 星数(近 20 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 49 --> 1268
    line [153, 151, 152, 150, 165, 170, 176, 186, 187, 193, 199, 204, 203, 213, 218, 224, 252, 378, 701, 1167]
```

2026-11-23 153 → 2026-12-22 1,167（+1,014）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ce140ab7acc7` · [字段定义](../../DATASET.md)*
