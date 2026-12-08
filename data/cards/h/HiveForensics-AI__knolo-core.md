# HiveForensics-AI/knolo-core

⭐ 193 · JavaScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/HiveForensics-AI/knolo-core) · [官网](https://knolo.org) · 组织维护

**AI agent 间共享与验证知识的框架（Knowledge Image/MCP）**

面向 agent 生态的知识层框架：把知识库打包为可携带、可验证的 Knowledge Image，用 SHA-256 digest 固定，通过 MCP 在本地挂载，检索返回 receipt id 与 state root 以供完整性核验；V6 的 KAR 从镜像中确定性检索最小证据集，支持可回放的评估与溯源。自身不调用模型、不运行 agent，模型由宿主管理。以 npm 包（core/cli/mcp/tools 等）与 Rust/Python 验证工具提供，兼容 V1–V4 旧制品迁移。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Knowledge Image 可挂载、校验、迁移，digest 固定与 fail-closed 验证
- KAR 确定性最小证据集检索，评估可回放并输出证据回执
- 通过 MCP 本地挂载知识镜像，local-first、无需向量库
- 提供 LangChain/LlamaIndex/Ollama 集成包与 CLI

## 适用场景

- 多个 agent 之间共享带完整性校验的知识包
- 需要可溯源、可审计检索证据的知识层场景
- 本地优先管理知识库而非依赖向量数据库

## 场景标签

`多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3: Knolo is the open framework AI agents use to share knowledge with one
> L21: This tree is Knolo 6.2.0. V6 adds KAR: deterministic retrieval of a minimum evidence set from a V5 Knowledge Image 
> L133: The boundary is intentional. Knolo owns the artifact, identity, evidence, roots, validation, deterministic plannin

## 星数曲线

```mermaid
xychart-beta
    title "HiveForensics-AI/knolo-core 星数(近 17 点)"
    x-axis ["2026-11-11", "2026-11-14", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 33 --> 207
    line [66, 108, 109, 51, 47, 151, 153, 151, 152, 150, 165, 170, 176, 186, 187, 193, 193]
```

2026-11-11 66 → 2026-12-08 193（+127）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `904690b5ace0` · [字段定义](../../DATASET.md)*
