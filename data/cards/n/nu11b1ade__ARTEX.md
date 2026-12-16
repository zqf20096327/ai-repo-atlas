# nu11b1ade/ARTEX

⭐ 4 · Go · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/nu11b1ade/ARTEX) · 个人维护 · 中文 README

**AI 自主渗透测试系统（Go 后端+Next.js 前端）**

RuoJi6/ARTEX v0.3.25 的二次开发版本，保留原提交历史与 AGPL-3.0 许可证，Norma 依赖切换到 nu11b1ade/Norma v0.4.3。提供仪表盘、任务管理、会话/工具调用展示、探索链路、资产覆盖图、流量录制、人在环路审批拦截、Agent 管理与 LLM 配置等模块；支持从 ScopeSentry 同步资产、任务情报自动记录凭据与敏感数据。依赖 PostgreSQL，探索需配置 LLM API key。提供一键脚本、Docker Compose、预编译二进制与源码编译四种安装方式，附生产部署（Host 网络+Nginx HTTPS+Basic Auth）、备份迁移与页面一键更新机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 人在环路审批：任务内拦截审批、审批卡片与审批记录详情
- 从 ScopeSentry 同步资产，供 agent 探索使用
- 内存与进程保护：容器 4 GiB/512 进程上限、单命令 2048 MiB/120s 超时
- 一键备份迁移与页面一键更新（校验、回滚机制）

## 适用场景

- 对授权目标执行 AI 驱动的自主渗透测试
- 将 ScopeSentry 资产数据导入后做覆盖图探索
- 需要 HTTPS、Basic Auth 与审批控制的公网生产部署
- 跨机器迁移任务数据与配置

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: AI 自主渗透测试系统（Go 后端 + Next.js 前端）
> L5: 本仓库为二次开发版本 nu11b1ade/ARTEX，基于 RuoJi6/ARTEX 的 v0.3.25 正式版本迁移，并保留 https://github.com/Autumn-27/ARTEX 的原始提交历史与 AGPL-3.0
> L64: > 依赖数据库 **PostgreSQL**；探索需配置 **LLM**（`ANTHROPIC_API_KEY` 或 `OPENAI_API_KEY`，也可在 UI 里配）。

## 星数曲线

```mermaid
xychart-beta
    title "nu11b1ade/ARTEX 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-16"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-10 3 → 2026-12-16 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `7970e38e9c8f` · [字段定义](../../DATASET.md)*
