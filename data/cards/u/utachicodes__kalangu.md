# utachicodes/kalangu

⭐ 3 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/utachicodes/kalangu) · [官网](https://kalangu.utachi.website/) · 个人维护

**在按键功能机上运行 AI agent 的 TypeScript 工具包**

开源 TypeScript 工具包，用于构建可运行在 USSD 与 SMS 通道上的 AI agent，覆盖包括基础按键机在内的任意手机。核心机制：类型化 turn（say/choose/ask/confirm）按通道渲染；budgeter 按 GSM-7 等编码计数分页，防止内容被静默截断；deferral 机制在 4 秒期限内未完成的模型步骤转由短信补发。提供 USSD/SMS 适配器、终端按键机模拟器与多语言支持。当前为 alpha 状态，API 可能变动，支付仅对接过假 provider。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 类型化 turn 机制：同一 agent 一次编写，渲染为 USSD 编号菜单、SMS 列表等通道格式
- budgeter 按 GSM-7/Unicode 编码计数并分页，避免 160 字符截断
- deferral：模型步骤超 4 秒期限时结束会话，结果经短信异步送达
- 支持按语言配置不同模型（ctx.model），内置语言选择菜单与检测

## 适用场景

- 为只有按键机、无移动数据的乡村用户提供 USSD/SMS 报告与问答服务
- 接入 Africa's Talking 网关开发 USSD/SMS agent
- 面向 Wolof、Hausa、Swahili 等非洲语言用户构建多语言对话服务

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: Kalangu is an open-source TypeScript toolkit for building AI agents that work
> L6: on any phone — including basic keypad phones. Write the agent once; it runs on
> L62: 1. **Typed turns.** The agent never writes text straight to a phone. It

## 星数曲线

```mermaid
xychart-beta
    title "utachicodes/kalangu 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5ac98f932979` · [字段定义](../../DATASET.md)*
