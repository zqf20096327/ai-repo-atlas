# mnemosyne-oss/mnemosyne

⭐ 3,887 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mnemosyne-oss/mnemosyne) · [官网](https://mnemosyne.site) · 组织维护

**给 AI agent 提供本地 SQLite 记忆层的库**

以 Python 包形式提供的 agent 记忆层：通过 pip 安装后使用单个 SQLite 数据库存储记忆，无需外部服务。提供 MCP 服务器（stdio/SSE）与 Python SDK（remember/recall）两种接入方式，覆盖 Cursor、Claude Code、Codex、Windsurf、OpenWebUI、OpenClaw、Hermes Agent 等平台。架构包含工作记忆、情景记忆（sqlite-vec + FTS5 混合检索）与 TripleStore 时序知识图，混合评分为向量相似度、FTS5 排名与重要度的加权组合。基准结果标注版本与评判模型差异，并撤回过无方法论的数值；支持可选双向同步与客户端加密。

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

- 单 SQLite 文件、零外部服务的本地记忆层（pip 一个纯 Python 依赖）
- 内置 MCP 服务器（stdio/SSE）+ Python SDK，适配 Cursor/Claude Code/Codex/OpenWebUI 等多平台
- BEAM 三层架构：工作记忆、sqlite-vec+FTS5 混合检索情景记忆、时序知识图 TripleStore
- 可选双向同步支持 Fernet/PyNaCl 客户端加密，远端仅见元数据

## 适用场景

- 给我的 agent 框架接入跨会话的长期记忆
- 用 MCP 配置一行接入现有编码助手工具链
- 在离线/本地环境下存储用户偏好与事实并检索
- 多设备间加密同步 agent 记忆数据

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: **Mnemosyne** is a universal, Hermes-first memory layer that works with any agent framework (Claude Code, Cursor, C
> L34: |**Any MCP client**|MCP (stdio/SSE)|One config line|
> L35: |**Any Python agent**|Direct SDK|`import mnemosyne`|

## 星数曲线

```mermaid
xychart-beta
    title "mnemosyne-oss/mnemosyne 星数(近 25 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3733 --> 3901
    line [3747, 3753, 3758, 3767, 3773, 3782, 3801, 3813, 3820, 3824, 3830, 3834, 3842, 3847, 3850, 3851, 3855, 3859, 3862, 3868, 3872, 3877, 3883, 3887, 3887]
```

2026-12-04 3,747 → 2027-01-02 3,887（+140）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7ed4d5a3db54` · [字段定义](../../DATASET.md)*
