# microsoft/FreeHand

⭐ 14,195 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/microsoft/FreeHand) · [官网](https://microsoft.github.io/FreeHand/) · 组织维护

**极简 agent harness：一个 bash 工具加自管理上下文的终端编码代理**

Freehand 是 AgentOpt 系列中的 agent harness：只给模型约 200 词的描述性 prompt、一个 bash 工具、由模型自管理上下文，以及显示上下文/token/成本/时间的仪表，其余决策交给模型。面向有能力自主决策的前沿模型，README 说明对较弱模型传统 harness 仍更好。提供终端、浏览器与桌面（beta）三种界面，支持会话恢复、流式 Markdown、成本显示与 HTML 导出；无沙箱与审批提示，命令以用户权限运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 仅一个 bash 工具加约 200 词描述性 prompt，由模型自定策略、超时与上下文
- 面向用户的仪表：上下文大小、token（含缓存占比）、成本与耗时
- 终端/浏览器/桌面三种界面，支持 ACP v1 供编辑器等本地客户端接入
- 接入 OpenAI、Anthropic、Bedrock、Azure、Vertex AI 及任意 OpenAI 兼容 API

## 适用场景

- 在终端用前沿模型执行修复失败测试等编码任务
- 用 headless 模式 freehand -p 做基准评测与自动化
- 通过 LiteLLM 等网关用一个 key 使用多家模型

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L18: **An agent harness that leaves the decisions to the model.**
> L20: Freehand gives a frontier model a runtime description of about 200 words, one `bash` tool, and control over its own
> L78: freehand login            # Continue with ChatGPT (Plus or Pro); or an API key: freehand login openai | anthropic

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/FreeHand 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 0 --> 15519
    line [950, 1701, 2458, 3388, 6184, 9395, 9981, 10611, 11043, 11446, 12057, 12386, 12948, 13332, 13619, 13823, 14047, 14195]
```

2026-12-04 950 → 2026-12-23 14,195（+13,245）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5016a8e613ac` · [字段定义](../../DATASET.md)*
