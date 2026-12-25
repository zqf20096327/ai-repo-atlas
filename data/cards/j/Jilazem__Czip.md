# Jilazem/Czip

⭐ 10 · Python · NOASSERTION · 推送 2026-10-15 · [GitHub](https://github.com/Jilazem/Czip) · 个人维护

**将 agent 会话压缩为可检索持久记忆包的工具**

czip 把 Claude Code、Codex、Grok、Hermes 等 agent 的完整会话历史压缩为 HKP1 格式（LZMA）持久包，新会话不解包，只加载约 1,500 token 的索引地图，再按需检索具体消息区间（search → range）。工具输出去重、会话合并、无损与有损两种模式，附带 Hermes 插件、斜杠命令与 7 工具 MCP server。引擎为纯标准库 Python 3.9+、零依赖；默认不联网，可选 --jev 外部 LLM 门控默认关闭。压缩比 8–35 倍不等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- map + 按需 range 读取模型：~1,500 token 索引替代整段历史
- 工具输出去重与 LZMA 压缩，实测压缩比 8–35 倍
- 提供 Hermes 插件、斜杠命令与 7 工具 MCP server
- 纯标准库实现（Python 3.9+，0 deps），隐私只读访问 state.db

## 适用场景

- 把长 agent 会话带到新对话时避免整段历史重复计费
- 跨会话检索旧决策、旧工具输出与被撤销的权限
- 合并处理同一任务的多个重复会话并归档源会话

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L19: **czip compresses an agent's full history into a persistent, searchable
> L166: Installs: `czip` CLI (`~/.local/bin`) + Hermes plugin (`/czip`,
> L213: |`hkp.py`|**engine** — pure stdlib (Python 3.9+, 0 deps): pack/read/search, CLI, state.db RO reader|

## 星数曲线

```mermaid
xychart-beta
    title "Jilazem/Czip 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-23", "2026-12-25"]
    y-axis "stars" 8 --> 11
    line [9, 10, 10]
```

2026-10-18 9 → 2026-12-25 10（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `23e705f8e189` · [字段定义](../../DATASET.md)*
