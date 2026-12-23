# rahatarch/brud

⭐ 45 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/rahatarch/brud) · 个人维护

**AI 代理软件的嵌入式内核运行时，供开发者组合代理系统**

BrudOS 为 Node.js 应用提供可嵌入的内核运行时，用于组合称为 Participant 的独立软件组件，内置内置工具调用解析（Brud 语法）、内核管理的 API 路由、事件订阅、拦截点、身份与调用链追踪，以及七项不可移除的 hardcore 基础服务。非官方 Participant 运行在 WASM Cage 中做隔离。可嵌入应用或作为本地守护进程运行，当前为 beta 状态，要求 Node.js 22+。面向构建代理引擎或 AI 兼容应用的开发者。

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

- 内置 Brud 语法的工具调用解析与操作路由引擎
- 七项以内容哈希固定的 hardcore 内核服务
- WASM Cage 隔离非官方 Participant（内存与 fuel 限制）
- npm 嵌入内核或以 npx 运行本地守护进程两种集成方式

## 适用场景

- 为编码代理组合文件系统、终端执行、代码索引等服务
- 将现有应用能力以 Participant 形式暴露给 AI 代理
- 以本地优先方式部署不依赖中心化托管引擎的代理系统

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An embeddable runtime for building agent-native software.
> L13: BrudOS gives your application a kernel for composing independent software components called **Participants**.
> L15: Embed it directly into your Node.js application or run it as a local daemon. Then assemble agent systems from reusa

## 星数曲线

```mermaid
xychart-beta
    title "rahatarch/brud 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-23"]
    y-axis "stars" 43 --> 47
    line [44, 45, 46, 45, 45]
```

2026-11-24 44 → 2026-12-23 45（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1e502c546e1a` · [字段定义](../../DATASET.md)*
