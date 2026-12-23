# niuwoai/willdeep-cli

⭐ 253 · Rust · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/niuwoai/willdeep-cli) · [官网](https://willdeep.com) · 个人维护

**面向开发者的自托管常驻 Runtime 编码 Agent，支持终端/浏览器/手机三端**

以 Rust 实现的常驻 Runtime Daemon 承载长时编码任务，TUI、Web 客户端与手机中继共享同一会话、审批与任务状态，客户端断开后任务可继续运行。每行改动可追溯到具体 Agent 与工具调用，子 Agent 委派由退出码验证，检查点回退与目标 token 预算跨重启累计，审批与用量账本留存本地。接任意 OpenAI 兼容或 Anthropic 端点，Web 模式无应用级多用户认证，设计为单可信操作者使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 常驻 Runtime Daemon，客户端断开后任务继续执行
- 每行改动可溯源到 Agent 与工具调用，含审计记录
- 子 Agent 委派带允许清单与退出码验证
- 支持 TUI、Web、手机中继、CLI JSON 输出四类客户端

## 适用场景

- 在终端发起编码任务，手机上审批，浏览器里回看结果
- 需要本地留存 Agent 用量与审批账本的团队
- 用 CLI/JSON 输出把编码任务接入脚本与 CI

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: WillDeep runs long-lived coding tasks on a local Runtime. The TUI, Web client and phone relay share the same sessio
> L114: - Rust Runtime Daemon with durable sessions, recovery and structured events

## 星数曲线

```mermaid
xychart-beta
    title "niuwoai/willdeep-cli 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-05", "2026-12-21", "2026-12-23"]
    y-axis "stars" 251 --> 254
    line [253, 252, 253, 253]
```

2026-11-24 253 → 2026-12-23 253（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ea9ebcff9444` · [字段定义](../../DATASET.md)*
