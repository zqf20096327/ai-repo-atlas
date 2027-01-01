# proxysoul/Empryo

⭐ 1,744 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/proxysoul/Empryo) · [官网](https://empryo.com/) · 个人维护

**多端编码 agent：映射代码库、按名改码并自查，可多代理协作**

Empryo 是面向桌面、终端和手机的编码 agent：先建立代码库映射判断改动影响范围，按函数/类名精确替换编辑，并在同一轮内运行 typecheck、lint 与测试自查修复；按项目记住决策与历史缺陷。Mito 功能可同时调度多个 agent 分工执行任务，未经确认不推送或发布。支持通过已有订阅（ChatGPT/Copilot/Grok/Kimi）、API key 或本地模型接入；提供 CLI、桌面应用与移动端，支持 ACP 协议接入编辑器。仓库公开源码为旧版 SoulForge v2，当前版本为闭源私有开发。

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

- 基于代码库映射预判改动影响后按名称精确编辑
- 同一轮内完成 typecheck/lint/测试的自查修复
- Mito 多 agent 调度，分任务开道并汇总需人工确认
- 支持已有订阅账号、API key、本地模型，并提供 ACP 接入编辑器

## 适用场景

- 在终端、桌面或手机上让 agent 完成代码修改并自动跑测试
- 用 Mito 同时驱动多个 agent 并行处理跨项目任务
- 在 CI 脚本或支持 ACP 的编辑器中运行同一编码 agent

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: A coding agent for your desktop, terminal and phone. It maps your code, edits it by name and checks its own work. Wh
> L41: Run `/login` and sign in with a subscription you have, like ChatGPT, Copilot, Grok or Kimi. An API key or a local m
> L77: Same agent, same map, same memory. Run it in the terminal, without a screen in scripts and CI, or in any editor tha

## 星数曲线

```mermaid
xychart-beta
    title "proxysoul/Empryo 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1641 --> 1753
    line [1650, 1652, 1658, 1659, 1662, 1663, 1665, 1669, 1675, 1676, 1681, 1683, 1686, 1690, 1691, 1694, 1696, 1697, 1698, 1709, 1715, 1731, 1741, 1744]
```

2026-12-03 1,650 → 2027-01-01 1,744（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `23f615bbb3d3` · [字段定义](../../DATASET.md)*
