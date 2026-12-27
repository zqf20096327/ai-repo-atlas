# gigialc/sandboxrouter

⭐ 17 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/gigialc/sandboxrouter) · [官网](https://www.sandboxrouter.ai) · 个人维护

**统一 API 路由 37 个 AI 沙箱服务商，按价格/速度自动选择与回退**

开源路由 SDK：为 AI agent 提供可运行代码的一次性沙箱，统一封装 37 个托管服务商与本地 Docker。通过 create/streamed exec/文件/清理等同一接口屏蔽各家 SDK 差异，按价格上限（maxHourlyUsd/quote()）、启动速度或指定列表选择服务商，失败或限流时自动回退到下一个；每次尝试记录在 sbx.attempts，sbx.native 可透传服务商原生功能。提供 TypeScript、Python、HTTP API 与 CLI（sandboxrouter gc 清理遗留沙箱）。需 Node 20+ 与所用服务商的 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接口接入 37 个托管沙箱服务商与本地 Docker
- 按价格（含 quote() 报价）、速度或指定列表路由，失败自动回退
- 附各服务商实测价格表与真实账户检查结果
- 本地沙箱台账与 sandboxrouter gc 清理崩溃残留

## 适用场景

- 给 AI agent 的代码执行环节接入多家沙箱服务商并自动切换
- 按成本上限选择最便宜的沙箱并预估运行费用
- 用本地 Docker 免费运行 agent 代码沙箱

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **One API for every sandbox.** A free, open-source router for the places an AI agent can run code: 37 hosted provide
> L29: AI agents need a disposable computer to run code a model wrote: install packages, run tests, do an RL rollout. Doze
> L37: - **TypeScript, Python, HTTP and a CLI.** Plus desktops and phones for computer-use models.

## 星数曲线

```mermaid
xychart-beta
    title "gigialc/sandboxrouter 星数(近 11 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 18
    line [3, 4, 5, 9, 10, 12, 13, 15, 16, 17, 17]
```

2026-11-28 3 → 2026-12-27 17（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `02645c02053f` · [字段定义](../../DATASET.md)*
