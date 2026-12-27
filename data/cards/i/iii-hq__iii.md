# iii-hq/iii

⭐ 19,005 · Rust · 推送 2026-12-26 · [GitHub](https://github.com/iii-hq/iii) · [官网](https://iii.dev) · 组织维护

**连接函数、agent、API 与模型为可组合系统的引擎**

iii 以 Function 为单一原语的组织方式，将服务、agent、工具以 worker 形式接入一个引擎；提供 worker.call 与 worker.observe 两个操作，任何 worker 可调用或观察其他 worker 的函数。引擎持有实时 Function 注册表，执行链路可经 OTLP 导出追踪；项目通过 Compose 文件定义并在任意基础设施运行。提供 Rust 引擎与 CLI，SDK 覆盖 TypeScript、Python、Rust、Go，引擎与 CLI 采用 Elastic License 2.0。面向需要整合多服务的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.8 天,年发版 100,54 位贡献者
- 涨星:近 1 天 **+3**(自 20261016 起算)
- 安装:npm 包 `iii-sdk` 月下载 153,107

## 能力要点

- Function 单一原语 + call/observe 两个操作组织系统
- 引擎维护实时 Function 注册表，供开发者与 agent 发现
- 跨语言跨机器的单链路追踪，支持 OTLP 导出
- TypeScript/Python/Rust/Go 四语言 SDK

## 适用场景

- 把多语言服务、agent 与工具接入同一可组合系统
- 为 agent 提供可发现的服务注册表
- 以 Compose 文件统一启动与升级整个服务栈

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L33: iii removes that work with one primitive, the **Function**. Services, agents, and tools connect to one engine as wo
> L61: |**D**|Discoverability|The engine holds a live registry of every Function. It's always up to date so developers and

## 星数曲线

```mermaid
xychart-beta
    title "iii-hq/iii 星数(近 26 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 18973 --> 19009
    line [18977, 18976, 18978, 18976, 18981, 18977, 18976, 18979, 18984, 18987, 18996, 18997, 18998, 18997, 18996, 19006, 19005, 19006, 19002, 19000, 19001, 18998, 18997, 19003, 19005, 19005]
```

2026-11-28 18,977 → 2026-12-27 19,005（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `32fc13df34d9` · [字段定义](../../DATASET.md)*
