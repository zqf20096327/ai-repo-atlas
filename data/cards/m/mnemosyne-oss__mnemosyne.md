# mnemosyne-oss/mnemosyne

⭐ 3,872 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/mnemosyne-oss/mnemosyne) · [官网](https://mnemosyne.site) · 组织维护

**给 AI Agent 提供本地 SQLite 记忆层的 Python 库**

面向 Agent 框架的通用记忆层：以单个 SQLite 文件为存储，通过 MCP 服务器、Python SDK 或平台原生接入，为 Hermes、Claude Code、Cursor、OpenWebUI 等 8+ 目标提供 remember/recall 记忆读写。架构包含工作记忆、情景记忆（sqlite-vec+FTS5 混合检索）与三元组时序知识图，混合打分（向量 50%+FTS 30%+重要性 20%），二值向量压缩 384 维嵌入至 48 字节。可选端到端加密的双向同步；基准数字为 v3.0.0 时点结果，LongMemEval 结果已撤回待重跑。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器（stdio/SSE）+ Python SDK 双接入方式
- 三层记忆架构：工作记忆、情景记忆、时序知识图 TripleStore
- sqlite-vec+FTS5 混合检索，二值向量 32x 压缩，无外部向量库
- 同步支持 Fernet/PyNaCl 客户端加密，仅元数据上送

## 适用场景

- 为自定义 Python Agent 添加长期记忆存储与召回
- 通过 MCP 给 Cursor/Claude Code 等客户端挂载记忆工具
- 本地离线环境保存用户偏好并跨设备加密同步

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: **Mnemosyne** is a universal, Hermes-first memory layer that works with any agent framework (Claude Code, Cursor, C
> L35: |**Any Python agent**|Direct SDK|`import mnemosyne`|

## 星数曲线

```mermaid
xychart-beta
    title "mnemosyne-oss/mnemosyne 星数(近 25 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 3698 --> 3883
    line [3713, 3716, 3720, 3730, 3742, 3747, 3753, 3758, 3767, 3773, 3782, 3801, 3813, 3820, 3824, 3830, 3834, 3842, 3847, 3850, 3851, 3855, 3859, 3862, 3868]
```

2026-11-28 3,713 → 2026-12-27 3,868（+155）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `872a836d28c3` · [字段定义](../../DATASET.md)*
