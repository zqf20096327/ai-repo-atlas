# sertdisk/OpenCode-Model-Router

⭐ 14 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/sertdisk/OpenCode-Model-Router) · 个人维护

**OpenCode 插件：为每个 agent 配置三级模型回退链与本地 Web UI**

面向 OpenCode v2.x（2.6.1+）的插件，为每个 agent 提供主/备/三选模型链，主模型限流或故障时自动切换到链中下一步。链配置写入单个 JSON 状态文件，由插件自带的本地 Web UI（127.0.0.1:37337）读写并应用；检测到 oh-my-opencode-slim 时以原生 agents.model 数组写入、由其自身 failover 引擎接管，否则用 session.hook("retry") 自行切换。零依赖，仅依赖 Bun/Node 内建模块，仅 MIT 许可。安装脚本面向 Windows，macOS/Linux 需手动复制文件。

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

- 每个 agent 三槽位模型链（primary→secondary→tertiary）自动回退
- 本地 Web UI 与 /model-router 终端交互两种配置方式
- Provider 限定的模型引用：同一模型经不同 provider 视为独立链步骤
- 每次写入前生成 .model-router.bak 备份，零依赖单文件插件

## 适用场景

- OpenCode 中某 agent 的模型被限流或宕机时自动切换到备用模型
- 为多个 agent（含自定义子 agent 与隐藏维护 agent）批量分配模型链
- 避免手工编辑 JSON 配置文件出错

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: OpenCode v2.x plugin
> L16: **Built for OpenCode v2.x (2.6.1+)** — uses the OpenCode V2 plugin API (`agent.list`, `model.list`, `agent.transfor
> L25: **OpenCode Model Router** adds a missing layer on top of OpenCode:

## 星数曲线

```mermaid
xychart-beta
    title "sertdisk/OpenCode-Model-Router 星数(近 7 点)"
    x-axis ["2026-10-28", "2026-11-20", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-29"]
    y-axis "stars" 3 --> 15
    line [4, 5, 11, 12, 13, 14, 14]
```

2026-10-28 4 → 2026-12-29 14（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `872c3291546e` · [字段定义](../../DATASET.md)*
