# mnemosyne-oss/mnemosyne

⭐ 3,887 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/mnemosyne-oss/mnemosyne) · [官网](https://mnemosyne.site) · 组织维护

**给 AI Agent 提供本地 SQLite 记忆层的 Python 库**

Mnemosyne 是一个面向 Agent 框架的通用记忆层，以单一 SQLite 文件存储，pip 安装即用、无外部服务依赖。通过 MCP 服务器、Python SDK、OpenWebUI 桥接文件或 OpenClaw provider 等方式接入 Cursor、Claude Code、Codex、Windsurf 等 8 类以上平台。内部 BEAM 架构包含工作记忆、情景记忆（sqlite-vec+FTS5 混合检索）与时间知识图三元组库，混合打分为 50% 向量相似度+30% FTS5+20% 重要性；嵌入经二值化压缩为 48 字节 Hamming 距离检索，无需外部向量库。支持可选端到端加密的双向同步、CLI 与基准测试报告。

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

- MCP 服务器（stdio/SSE）与 Python SDK 双接入方式，适配任意 MCP 客户端或 Python Agent
- BEAM 三层记忆架构：工作记忆、sqlite-vec+FTS5 混合检索情景记忆、时间知识图
- 二值化嵌入压缩 384 维向量至 48 字节，检索全程在 SQLite 内完成
- 可选同步服务支持客户端加密（Fernet/PyNaCl），密钥不出本机

## 适用场景

- 为自建 Python Agent 添加持久记忆能力
- 在 Cursor/Claude Code 等客户端中通过 MCP 挂载记忆服务
- 在无云端依赖的本地环境运行记忆系统
- 多设备间加密同步 Agent 记忆数据

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: **Mnemosyne** is a universal, Hermes-first memory layer that works with any agent framework (Claude Code, Cursor, C
> L189: - **Working memory** -- Hot context, auto-injected before LLM calls, size-capped
> L193: **Hybrid scoring:** 50% vector similarity + 30% FTS5 rank + 20% importance, all inside SQLite.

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `78cf5f919a63` · [字段定义](../../DATASET.md)*
