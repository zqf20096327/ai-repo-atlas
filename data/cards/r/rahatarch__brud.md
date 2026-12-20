# rahatarch/brud

⭐ 45 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/rahatarch/brud) · 个人维护

**构建 agent 原生软件的可嵌入运行时/内核框架**

BrudOS 是嵌入 Node.js 应用或以本地守护进程运行的内核，用内核、Participants（提供 API 的独立组件）、Compositions 组装 agent 系统；内置 Brud 语法的工具调用解析与路由、事件订阅、拦截器扩展、身份与调用链追踪，七个硬核服务由内容哈希固定且不可移除；非官方 Participant 运行于 WASM Cage 沙箱（内存/燃料受限）。当前为 beta，需 Node.js 22+，仅本地执行（v0.2 计划集中部署），Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内核+Participants+Compositions 的组件组装模型
- 内置 Brud 语法的工具调用解析与路由引擎
- WASM Cage 沙箱隔离非官方 Participant（内存/燃料限制）
- 身份签发与调用链追踪、事件与拦截器扩展机制

## 适用场景

- 为应用快速搭建 agent 引擎而无需自建工具调用与路由机制
- 构建 coding-agent 引擎（文件、终端、代码索引、历史等服务组合）
- 将现有应用能力以 Participant 形式暴露给 AI agent 调用

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An embeddable runtime for building agent-native software.
> L13: BrudOS gives your application a kernel for composing independent software components called **Participants**.
> L73: **Kinds** define the operations Participants provide. **Brud syntax** gives AI models a readable and writable way t

## 星数曲线

```mermaid
xychart-beta
    title "rahatarch/brud 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-20"]
    y-axis "stars" 43 --> 47
    line [44, 45, 46, 45, 45]
```

2026-11-21 44 → 2026-12-20 45（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2838cd8ef7e2` · [字段定义](../../DATASET.md)*
