# microsoft/FreeHand

⭐ 13,332 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/microsoft/FreeHand) · [官网](https://microsoft.github.io/FreeHand/) · 组织维护

**把决策交给模型的极简 coding agent harness（CLI/桌面）**

Microsoft Research AgentOpt 系列中的 agent harness：只给模型约 200 词的描述性 prompt、一个 bash 工具和上下文/成本/时间计量，由模型自行管理上下文与命令超时。面向 frontier 模型设计，README 说明弱模型下传统 harness 反而得分更高。支持终端交互、headless 运行、浏览器界面与 beta 桌面应用，通过 ACP v1 供编辑器接入；无沙箱与审批提示，命令以用户权限直接运行，官方建议在容器/VM 中使用。macOS/Linux 可用，原生 Windows 尚未发布。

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

- 仅一个 bash 工具与约 200 词描述性 prompt，模型自管上下文与超时
- 每轮展示上下文大小、token、成本与时间的计量信息
- 终端、浏览器（freehand web）与桌面应用共享会话，支持 ACP v1
- 支持 OpenAI/Anthropic/Bedrock/Azure/Vertex 及任意 OpenAI 兼容 API

## 适用场景

- 在终端用对话方式让模型完成编码任务并继续上次会话
- headless 模式批量执行如修复失败测试的任务
- 通过 ACP 接入编辑器等本地客户端
- 在桌面应用中查看文件变更、Git 与会话回放

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: **An agent harness that leaves the decisions to the model.**
> L20: Freehand gives a frontier model a runtime description of about 200 words, one `bash` tool, and control over its own
> L116: For weaker models these presets are a crutch; for frontier models they become a cage. Freehand follows one rule:

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/FreeHand 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 14570
    line [950, 1701, 2458, 3388, 6184, 9395, 9981, 10611, 11043, 11446, 12057, 12386, 12948, 13332]
```

2026-12-04 950 → 2026-12-19 13,332（+12,382）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `938245aa4f84` · [字段定义](../../DATASET.md)*
