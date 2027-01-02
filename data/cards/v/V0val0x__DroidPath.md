# V0val0x/DroidPath

⭐ 18 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/V0val0x/DroidPath) · [官网](https://v0val0x.github.io/DroidPath/) · 个人维护

**让 AI agent 通过无障碍树控制 Android 手机的 MCP 服务器**

Rust + Kotlin 实现的 MCP 服务器与确定性 QA 运行器：向 AI agent 提供实时无障碍树（Shadow DOM）而非截图，用持久化 A* 图记住多屏路线，对支付/删除类操作返回 requires_confirmation 确认门，导出零 PII 的 JUnit XML 与 OpenTelemetry 轨迹。提供 16 个 MCP 工具、Python SDK、npm 包装器与手机端 Companion 应用，无需 root。限制：仅支持 Android，无法读取不暴露无障碍节点的应用（如游戏、自定义画布）。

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

- 通过无障碍树按名称点按控件，避免截图+视觉编码
- 持久化 A* 路线图，一次调用重放已知多屏路径
- 支付/删除等危险操作的运行时确认门与 FLAG_SECURE 屏蔽
- run-flow YAML 确定性 QA 运行器，支持 JUnit XML 与 OTLP 轨迹

## 适用场景

- 让 AI agent 帮我在 Android 手机上完成多步操作
- 在 CI 中用 YAML 流程做确定性 Android 冒烟测试
- 拦截 agent 误触支付、删除等危险按钮
- 用本地模型（Ollama）在手机上跑私有 agent

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: DroidPath: Android control for AI agents through the accessibility tree, not screenshots
> L5: **Stop burning vision tokens to tap Android buttons.** DroidPath is a Rust + Kotlin MCP server and deterministic QA 
> L85: AI Agent / CI Runner ──► droidpath-mcp (Rust) ──► ADB loopback / Relay ──► android-daemon (Kotlin)

## 星数曲线

```mermaid
xychart-beta
    title "V0val0x/DroidPath 星数(近 9 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-14", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 13 --> 18
    line [14, 15, 14, 15, 16, 15, 16, 17, 17]
```

2026-12-09 14 → 2027-01-02 17（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `862dff30d28a` · [字段定义](../../DATASET.md)*
