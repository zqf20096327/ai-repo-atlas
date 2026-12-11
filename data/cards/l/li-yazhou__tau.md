# li-yazhou/tau

⭐ 4 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/li-yazhou/tau) · 个人维护 · 中文 README

**极简可改造的个人 Agent Harness：理解 agent 内部机制并运行真实实验**

以 TypeScript 编写的最小化 Agent Harness，仅 1 个生产依赖（zod），面向想深入理解 agent 内部结构与做真实实验的开发者。六层架构覆盖模型协议、核心循环、Fail-Closed 安全、工具与 MCP 生态、多表面（CLI/ACP/HTTP 控制平面）与可观测性评估；提供 15 分钟代码导读、离线轨迹评估框架（--mock）与单元测试，通过 pnpm 从源码运行，需 Node.js 22+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六层 Harness 架构：SSE 协议解析、并发循环、Fail-Closed 安全、MCP、多表面、可观测与评估
- 4 级安全策略：硬禁止物理文件删除、symlink 逃逸防护、写入前快照与 macOS Seatbelt/Docker 沙箱
- 树状 JSONL 会话、SessionTracer 追踪与确定性离线轨迹评估框架
- 仅 1 个生产依赖 zod，全部代码可端到端阅读并直接改造

## 适用场景

- 阅读/fork 源码以理解 agent loop、安全策略与 MCP 客户端的实现细节
- 在离线 mock 模式下运行确定性轨迹评估实验
- 将其改造为自己的个人编码助手（配置任意 OpenAI 兼容 API）
- 接入 ACP/Paseo 作为 provider 插件

## 场景标签

`编码 Agent` `Agent 框架` `模型评测` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L14: A minimal, strictly-typed, hackable **Agent Harness** built with **1 production dependency (`zod`)** — designed for
> L16: > No heavyweight agent frameworks, no black-box orchestration SDKs. Every layer — from OpenAI-compatible SSE parsin
> L31: |**L1 · Model & Protocol**|Vendor-agnostic OpenAI-compatible SSE streaming (incl. `reasoning`/`reasoning_content`),

## 星数曲线

```mermaid
xychart-beta
    title "li-yazhou/tau 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-09 3 → 2026-12-11 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `298da7482732` · [字段定义](../../DATASET.md)*
