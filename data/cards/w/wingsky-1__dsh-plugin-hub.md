# wingsky-1/dsh-plugin-hub

⭐ 32 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/wingsky-1/dsh-plugin-hub) · 个人维护 · 中文 README

**给 DeepSeek Harness (DSH) web GUI 提供插件集合：通知、用量、MCP 管理等**

面向 DSH（DeepSeek Harness）的 Web GUI 插件集，经 npm 分发，提供聚合包与 4 个功能包：任务事件通知（浏览器/系统 toast、Bark/Webhook 推送）、多 provider 用量统计（内置 DeepSeek 官方与 OpenCode Go 适配器）、MCP 服务器管理（中间层收敛为 4 个原子工具、项目级/全局配置隔离）、插件开发的隔离环境浏览器验证。仅适配 DSH 0.3.0-rc.5（Node ^24.22.3 || >=26.13.1），不含 alpha；多个旧包已标记 deprecated 并给出迁移指引。当前处于有限维护阶段。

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

- 4 个功能包：任务通知、多 provider 用量统计、MCP 管理、隔离浏览器验证
- MCP 经中间层收敛为 4 个原子工具，控制上下文膨胀
- 用量统计支持自定义 mjs 适配器接入任意数据源
- npm 聚合包一键安装或按需单装

## 适用场景

- 任务完成/审批/错误时通过 Bark 或 Webhook 推送到手机
- 统计 DeepSeek 等多 provider 的每日用量与趋势报告
- 按工作空间管理 MCP 服务器配置并收敛上下文

## 场景标签

 · 领域:AI 工具/插件生态

## 证据(README 行号)

> L19: DSH（DeepSeek Harness）Web GUI 插件集，npm 分发：一键装全家桶，或按需单装。
> L33: 本插件集当前唯一适配 DeepSeek Harness `0.3.0-rc.5`（Cordis `4.2.1`，客户端 React `19.3.1`）。

## 星数曲线

```mermaid
xychart-beta
    title "wingsky-1/dsh-plugin-hub 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-10", "2026-12-26"]
    y-axis "stars" 31 --> 34
    line [32, 33, 32, 32]
```

2026-11-27 32 → 2026-12-26 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `772c2f3123a3` · [字段定义](../../DATASET.md)*
