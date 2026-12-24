# Kikobeats/isolated-function

⭐ 24 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Kikobeats/isolated-function) · [官网](https://isolated-function.js.org/) · 个人维护

**让 agent/插件/工作流在隔离 Node.js 进程中安全运行 JS**

一个 npm 库：把用户可定制的 JavaScript 函数模板包装成受控执行。代码运行在独立子进程中，通过 Node.js Permission Model 限制文件系统、网络、worker 与子进程访问，支持内存、墙钟与 CPU 时间限制，返回结果、日志、错误与耗时剖析数据。可解析代码中的 require/import 并经 esbuild 打包依赖，支持依赖白名单与跨调用复用。README 明确说明它不是 VM/微虚拟机级隔离，敌意多租户代码需配合更强运行时边界使用。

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

- 独立进程执行 + Node.js Permission Model 权限限制
- 内存/墙钟/CPU 时间三重资源限制
- 自动解析、安装并以 esbuild 打包依赖，支持白名单
- 返回 compile/spawn/run/total 等剖析数据

## 适用场景

- 为 AI agent 的函数模板提供受限执行环境
- 让产品支持用户自定义插件/webhook 转换逻辑
- 自动化工作流中运行不可信的用户代码片段

## 场景标签

 · 领域:开发工具/安全沙箱

## 证据(README 行号)

> L21: That code might be a function template for an AI agent, a customer-defined workflow, a plugin, a webhook transform,
> L44: - run untrusted code in a separate process
> L45: - restrict filesystem, network, worker, and child-process access through the Node.js Permission Model

## 星数曲线

```mermaid
xychart-beta
    title "Kikobeats/isolated-function 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-05", "2026-12-24"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-25 23 → 2026-12-24 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `bc7bdeaff963` · [字段定义](../../DATASET.md)*
