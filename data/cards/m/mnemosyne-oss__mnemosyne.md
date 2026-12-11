# mnemosyne-oss/mnemosyne

⭐ 3,782 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/mnemosyne-oss/mnemosyne) · [官网](https://mnemosyne.site) · 组织维护

**给 AI Agent 提供本地 SQLite 记忆层，一个 pip 依赖零云服务**

以 Python 库与 MCP 服务器形式提供的 Agent 记忆层：数据存于单个 SQLite 文件，支持工作记忆、情景记忆（sqlite-vec + FTS5 混合检索）与时间知识图谱三层架构，混合评分为 50% 向量相似度 + 30% FTS5 + 20% 重要度。嵌入向量经 MIB 二值化为 48 字节，无需外部向量数据库。提供 Python SDK、CLI（含 MCP stdio/SSE 服务器）与诊断/修复命令，并支持桌面与 VPS 间的可选双向同步及客户端加密。基准数据基于 v3.0.0 测量，作者声明部分数字已撤回待复测。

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

- BEAM 三层记忆架构：工作记忆/情景记忆/时间知识图谱
- MCP 服务器（stdio/SSE）与 Python SDK 两种接入方式
- 二值向量压缩 384 维 float32 至 48 字节，Hamming 距离完全在 SQLite 内计算
- 可选同步与 Fernet/PyNaCl 客户端加密

## 适用场景

- 为 Claude Code/Cursor 等客户端配置持久记忆
- 在自己的 Python Agent 中直接调用 remember/recall
- 本地优先场景下避免记忆数据上传云端
- 多设备间同步加密的 Agent 记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: **Mnemosyne** is a universal, Hermes-first memory layer that works with any agent framework (Claude Code, Cursor, C
> L34: |**Any MCP client**|MCP (stdio/SSE)|One config line|
> L169: **BEAM** (Bilevel Episodic-Associative Memory):

## 星数曲线

```mermaid
xychart-beta
    title "mnemosyne-oss/mnemosyne 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 3617 --> 3797
    line [3632, 3638, 3643, 3653, 3662, 3666, 3673, 3678, 3684, 3688, 3691, 3694, 3707, 3711, 3713, 3716, 3720, 3730, 3742, 3747, 3753, 3758, 3767, 3773, 3782, 3782]
```

2026-11-12 3,632 → 2026-12-11 3,782（+150）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `8c98da360ef1` · [字段定义](../../DATASET.md)*
