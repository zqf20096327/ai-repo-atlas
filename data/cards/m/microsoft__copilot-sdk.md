# microsoft/copilot-sdk

⭐ 10,802 · Java · MIT · 推送 2026-12-22 · [GitHub](https://github.com/microsoft/copilot-sdk) · 组织维护

**在应用中以编程方式接入 Copilot agent 运行时的多语言 SDK**

微软提供的 SDK，用于在应用中嵌入 Copilot 的 agent 工作流，覆盖 Python、TypeScript、Go、.NET、Java、Rust 六种语言。各语言 SDK 通过 protocol-4 JSON-RPC 驱动 Copilot agent 运行时（默认经 C ABI 加载原生 Rust 运行时，进程内托管），由运行时负责规划、工具调用与文件编辑，开发者定义 agent 行为。需 GitHub Copilot 订阅，或使用 BYOK 配置自有 API key；按 prompt 计入用量额度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六种语言官方 SDK（Node.js/Python/Go/.NET/Rust/Java），均遵循语义化版本
- 默认进程内加载原生 Rust 运行时，亦支持子进程或独立 runtime server（TCP 多租户）接入
- BYOK 模式支持配置 OpenAI、Microsoft Foundry、Anthropic 等 API key，无需 GitHub 认证
- 支持自定义 agent、skills 与工具，工具调用由各 SDK 权限处理器审批

## 适用场景

- 在自己的应用中嵌入 Copilot 的规划与工具调用能力
- 搭建多租户独立 runtime server 供多个 SDK 客户端共用
- 用自有 LLM 提供商的 API key 通过 BYOK 运行 agent 工作流

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L19: Embed Copilot's agentic workflows in your application with the Microsoft Copilot SDK for Python, TypeScript, Go, .N
> L21: The Microsoft Copilot SDK exposes the same engine behind Copilot CLI: a production-tested agent runtime you can inv
> L53: All SDKs drive the Copilot agent runtime over protocol-4 JSON-RPC. The runtime is a standalone component, separate 

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/copilot-sdk 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 10692 --> 10812
    line [10702, 10706, 10715, 10720, 10721, 10720, 10723, 10727, 10732, 10739, 10743, 10744, 10749, 10751, 10757, 10759, 10763, 10768, 10778, 10785, 10789, 10795, 10796, 10798, 10800, 10802, 10802]
```

2026-11-24 10,702 → 2026-12-23 10,802（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-22 · 置信度 high · 依据 README sha `a88895bc21e9` · [字段定义](../../DATASET.md)*
