# sertdisk/OpenCode-Model-Router

⭐ 14 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/sertdisk/OpenCode-Model-Router) · 个人维护 · 中文 README

**为 OpenCode v2 的每个 agent 配置三级模型回退链的插件**

OpenCode v2（2.6.1+）的插件，为每个 agent 提供主/备/第三共 3 个模型的回退链：主模型限流或宕机时按链切换。链写入单个 JSON 状态文件，通过本地 Web UI（127.0.0.1:37337）或终端 /model-router 命令管理，Apply 时先备份再写入 oh-my-opencode-slim 或 opencode.jsonc 配置。检测到 OMO-Slim 时由其原生 failover 接管，否则由插件的 session.hook("retry") 处理。安装脚本面向 Windows，macOS/Linux 需手动复制文件。零依赖，基于 Bun/Node 内置模块。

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

- 每个 agent 3 槽位模型链（primary→secondary→tertiary）自动回退
- 本地 Web UI 与 /model-router 终端命令两种管理方式，均不离开本机
- 模型引用按 {providerID, id, variant} 三元组去重，同一模型经不同 provider 视为不同链步骤
- 每次 Apply 前生成 .model-router.bak 备份，不新增配置键

## 适用场景

- 为 OpenCode 的多个 agent 批量配置模型回退链，避免单个模型限流中断会话
- 在 oh-my-opencode-slim 环境下用图形界面管理各 agent 的模型链
- 通过 HTTP API 或终端命令脚本化地管理模型配置

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: OpenCode v2.x plugin
> L16: **Built for OpenCode v2.x (2.6.1+)** — uses the OpenCode V2 plugin API (`agent.list`, `model.list`, `agent.transfor
> L48: |**Built-in fallback**|For agents oh-my does not manage (and for plain OpenCode), a `session.hook("retry")` handler

## 星数曲线

```mermaid
xychart-beta
    title "sertdisk/OpenCode-Model-Router 星数(近 7 点)"
    x-axis ["2026-11-01", "2026-11-20", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-26", "2027-01-02"]
    y-axis "stars" 3 --> 15
    line [4, 5, 11, 12, 13, 14, 14]
```

2026-11-01 4 → 2027-01-02 14（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `eb7f5d87c4f6` · [字段定义](../../DATASET.md)*
