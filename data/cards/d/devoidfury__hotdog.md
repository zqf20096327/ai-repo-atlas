# devoidfury/hotdog

⭐ 34 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/devoidfury/hotdog) · 个人维护

**零依赖的本地模型 agent harness，面向个人硬件运行**

面向本地开源权重模型的 agent harness（coding agent）：通过 Bun 直接从源码运行，零依赖、无构建步骤，也可经 npm 安装同名包。接入 llama.cpp、llama-swap、vllm 或任意 OpenAI 兼容端点，在自有硬件上跑完整 agent 栈。提供工具调用、扩展架构、profiles、skills、上下文压缩、MCP 客户端、子代理与工作流图、工具调用审批、JSONL 机器接口，以及 one-shot/交互式 CLI/Web UI 多种模式。安全方面默认进程外执行工具，Linux/macOS 可启用 bwrap/seatbelt 沙箱围栏；Windows 未测试。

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

- 零依赖：仅要求 Bun ≥1.4.3，从源码直接运行，无 npm install 与构建步骤
- 接入 llama.cpp/llama-swap/vllm 等本地后端及任意 OpenAI 兼容端点
- 扩展架构、profiles、MCP 客户端、子代理与工作流图
- 工具进程外执行，Linux/macOS 支持 bwrap/seatbelt 围栏，默认 userGate 审批

## 适用场景

- 在自己的硬件上用本地开源模型跑 coding agent，不经云服务
- 通过 profiles 和扩展组合出定制的 agent 工具集与行为
- 以 JSONL over stdio 机器接口将 agent 集成到其他程序
- 对供应链敏感的场景：从可读源码运行、锁定 git tag、npm provenance 验证

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **agent harness built for local, open-weight models.** Point it at llama.cpp, llama-swap, vllm, or any OpenAI-compat
> L5: **Zero dependencies** - bring your own Bun and hotdog will run from source code. No `npm install`, no `node_modules`
> L178: |llama.cpp / llama-swap|daily-driven, supported|

## 星数曲线

```mermaid
xychart-beta
    title "devoidfury/hotdog 星数(近 10 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-21"]
    y-axis "stars" 23 --> 35
    line [24, 25, 26, 27, 28, 29, 32, 33, 34, 34]
```

2026-11-22 24 → 2026-12-21 34（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a0bdb3f2018b` · [字段定义](../../DATASET.md)*
