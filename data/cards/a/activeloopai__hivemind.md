# activeloopai/hivemind

⭐ 1,683 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/activeloopai/hivemind) · [官网](https://deeplake.ai/hivemind) · 组织维护

**把 agent 会话轨迹沉淀为可复用技能的共享记忆层**

为多个编码 agent（Claude Code、OpenClaw、Codex、Cursor 等）提供跨会话、跨成员的共享记忆：将每次会话的 prompt、工具调用与响应以结构化轨迹存入 Deeplake，后台把重复模式编为 SKILL.md 技能并实时同步到团队所有 agent；检索采用词法+语义混合，嵌入关闭时回退 ILIKE。数据可存自托管 bucket（BYOC）。LoCoMo 基准上自称比无共享记忆基线省 25% 成本、1.7× 更少 token。提供一键安装脚本与 npm 安装路径，含 headless/CI 的 token 登录方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 捕获会话轨迹并编为 SKILL.md 可复用技能，实时同步到团队各 agent
- 词法+语义混合检索，嵌入关闭时 ILIKE 词法回退
- BYOC：数据可存自有 GCS/Azure/S3 或本地 bucket
- 安装器自动检测机器上的受支持 agent 并接线 hooks

## 适用场景

- 团队编码 agent 共享迁移/调试经验，避免重复推导
- 通过共享记忆降低长上下文问答的 token 与成本
- 集中管理多个 agent 的记忆与会话记录

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17:  Auto-learning, cloud-backed shared brain for Claude Code • OpenClaw • Codex • Cursor • Hermes • pi • Claude Cowork
> L29: **Beyond memory.** Hivemind doesn't just remember. It mines your team's traces for repeated patterns and codifies t

## 星数曲线

```mermaid
xychart-beta
    title "activeloopai/hivemind 星数(近 20 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 1656 --> 1683
    line [1659, 1658, 1659, 1660, 1661, 1664, 1663, 1665, 1664, 1667, 1668, 1672, 1673, 1675, 1676, 1677, 1679, 1680, 1681, 1681]
```

2026-11-25 1,659 → 2026-12-24 1,681（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `716e49701fea` · [字段定义](../../DATASET.md)*
