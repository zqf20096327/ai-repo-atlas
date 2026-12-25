# rexumbrae369/GHOST

⭐ 4 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/rexumbrae369/GHOST) · [官网](https://github.com/rexumbrae369/GHOST) · 个人维护

**为 LLM agent 计划提供沙箱执行与审计的运行时**

GHOST 将一个目标转为 schema 校验的计划，按 deny-by-default 策略逐步授权，在 Landlock、seccomp 或 wasmtime 沙箱下执行，并把每条决策先写入 SHA-256 哈希链审计日志。路由优先使用本地 provider，仅在 workspace 显式选择启用时调用托管模型。组件由 Rust（核心/CLI/沙箱/审计）与 Go（网关与 provider 适配，跟踪于 issue #231）构成；沙箱特性仅限 Linux。当前尚无发布版本，需从源码构建。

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

- deny-by-default 策略 + Landlock/seccomp/wasmtime 内核级沙箱执行
- SHA-256 哈希链 JSONL 审计日志，可检测篡改与重排
- 本地优先路由，仅 workspace 显式 opt-in 才调用托管模型
- 提供 ghost doctor 沙箱逃逸探针与可复现基准测试

## 适用场景

- 在内核强制沙箱中运行不可信的 agent 计划
- 需要对 agent 每步决策做防篡改审计的场景
- 本地模型优先、限制外部托管模型调用的 agent 编排

## 场景标签

 · 领域:LLM 基础设施/agent 运行时安全

## 证据(README 行号)

> L11: GHOST turns a goal into a schema-validated plan, authorizes each step against a deny-by-default
> L61: |`ghost-gateway`, `ghost-providers`|Go|HTTP and SSE edge, provider adapters, router (#231)|Yes, on the request path

## 星数曲线

```mermaid
xychart-beta
    title "rexumbrae369/GHOST 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-24 4 → 2026-12-25 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `93298daa3036` · [字段定义](../../DATASET.md)*
