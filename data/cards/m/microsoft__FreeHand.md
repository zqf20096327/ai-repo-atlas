# microsoft/FreeHand

⭐ 14,870 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/microsoft/FreeHand) · [官网](https://microsoft.github.io/FreeHand/) · 组织维护 · 中文 README

**极简 agent harness CLI：把决策交给前沿模型本身**

Freehand 是微软出品的编码 agent 运行壳：只给模型约 200 词的描述性提示、一个 bash 工具、自管上下文与一个显示上下文/成本/耗时的仪表，不做预设工作流与固定压缩。提供终端、浏览器（freehand web）与桌面应用三种界面，支持 ACP v1 供编辑器接入，可切换多家模型服务商。官方注明适合前沿模型，弱模型场景传统 harness 表现更好；无沙箱与审批提示，建议在容器/VM 中运行不可信代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 仅一个 bash 工具加约 200 词提示，上下文由模型自管
- 模型每轮可见自己的仪表：上下文、tokens、成本与耗时
- 终端、浏览器与桌面应用共享会话与设置，支持 ACP v1
- 支持 OpenAI/Anthropic/Bedrock/Azure/Vertex 等多服务商登录

## 适用场景

- 在终端里让前沿模型自主完成修复失败测试等编码任务
- 用 freehand -p 无头模式做基准评测与自动化
- 在浏览器或桌面应用中继续终端里开始的会话
- 通过 LiteLLM 等网关用一个 key 使用多家模型

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L18: **An agent harness that leaves the decisions to the model.**
> L20: Freehand gives a frontier model a runtime description of about 200 words, one `bash` tool, and control over its own
> L144: |What tools to use (execution)|dozens of pre-designed tools|one `bash` tool, from which the model builds what the 

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/FreeHand 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 0 --> 16262
    line [950, 1701, 2458, 3388, 6184, 9395, 9981, 10611, 11043, 11446, 12057, 12386, 12948, 13332, 13619, 13823, 14047, 14195, 14379, 14527, 14637, 14791, 14870, 14870]
```

2026-12-04 950 → 2026-12-29 14,870（+13,920）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0794d062551b` · [字段定义](../../DATASET.md)*
