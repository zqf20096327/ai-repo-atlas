# yantrikos/yantrikdb-hermes-plugin

⭐ 100 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/yantrikos/yantrikdb-hermes-plugin) · [官网](https://yantrikdb.com) · 个人维护

**为 Hermes Agent 提供 yantrikdb 自维护记忆的 pip 插件**

将 YantrikDB 记忆引擎作为 Hermes Agent 的记忆 provider 以独立插件分发：内嵌模式默认，pip 安装后注册到 Hermes 主目录即可使用。提供去重规范化、矛盾追踪与冲突解决、带 why_retrieved 的可解释召回、时间上下文图谱、生命周期维护、召回基准测试，以及自导向循环（缺口→任务→议程）、多代理舰队隔离与共享、知识包挂载、每轮守卫规则注入等机制。维护者声明上游不再合并新记忆 provider，故以独立插件形式发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自导向记忆循环：识别知识缺口、排队任务并向代理提交议程
- 可解释召回：每条结果附带 why_retrieved 评分理由
- 矛盾追踪（conflicts/resolve_conflict）与幂等写入去重
- 签名知识包可挂载/卸载，嵌入空间不匹配时拒绝挂载

## 适用场景

- 长会话压缩前注入高显著度记忆，避免约束丢失
- 多人共用代理时按用户隔离记忆命名空间
- 24/7 常驻代理按节奏自动执行记忆整理维护

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: > **YantrikDB as a memory provider for Hermes Agent.** Self-maintaining memory — canonicalizes duplicates, surfaces
> L23: pip install yantrikdb-hermes-plugin   # ~23 MB download, no torch; same Python env as Hermes

## 星数曲线

```mermaid
xychart-beta
    title "yantrikos/yantrikdb-hermes-plugin 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 94 --> 101
    line [95, 96, 95, 96, 97, 98, 99, 100, 100]
```

2026-11-02 95 → 2026-12-05 100（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `6f648790ae18` · [字段定义](../../DATASET.md)*
