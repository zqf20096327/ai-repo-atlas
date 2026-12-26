# agentfront/enclave

⭐ 10 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/agentfront/enclave) · [官网](https://enclave.agentfront.dev) · 组织维护

**给 AI agent 生成代码用的 JS 沙箱，安全执行与隔离**

Enclave 是一个 JavaScript 沙箱，用于在受控环境下运行语言模型生成的 AgentScript：脚本先经静态检查与重写，再在受限 realm 中执行，只能访问宿主提供的 globals 与工具，并受时间、迭代、工具调用与内存限制。提供 Node.js 与浏览器（嵌套沙箱 iframe）两套运行时，以及 broker/client/react 组成的 NDJSON 流式层。README 明确其非进程隔离、内存限制不含部分对象、streaming 层无认证与加密等边界。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 静态允许列表检查 + 运行时重写 + 受限 realm 的多层执行路径
- Node.js 沙箱支持时间/迭代/工具调用/内存限制及可选 worker pool
- 浏览器沙箱基于两层嵌套 sandbox iframe 与严格 CSP
- broker/client/react 提供基于 HTTP 的 NDJSON 流式会话

## 适用场景

- 在 Node.js 服务中安全执行 LLM 生成的工具调用脚本
- 在浏览器端运行模型生成的脚本而不暴露文档环境
- 通过 broker 为客户端流式提供脚本执行结果

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: Enclave runs AgentScript, the subset of JavaScript that a language model writes to call your tools, under your cont
> L48: - **Node.js runtime** (`@enclave-vm/core`): runs a validated script in a realm that holds only the allowed globals,

## 星数曲线

```mermaid
xychart-beta
    title "agentfront/enclave 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-25 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `57b9cd6b60be` · [字段定义](../../DATASET.md)*
