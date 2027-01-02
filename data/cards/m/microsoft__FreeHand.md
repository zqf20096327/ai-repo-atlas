# microsoft/FreeHand

⭐ 15,622 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/microsoft/FreeHand) · [官网](https://microsoft.github.io/FreeHand/) · 组织维护

**极简 agent harness：只给模型一个 bash 工具与自主上下文管理**

microsoft 出品的命令行 agent harness，设计上只提供约 200 词的描述性运行时提示、单一 bash 工具、模型自管的上下文与一个显示上下文/成本/耗时的仪表。提供终端 CLI、浏览器界面与桌面应用（beta），支持会话恢复、流式 Markdown、模型切换与 HTML 导出，并可通过 ACP v1 供编辑器接入。无沙箱、无审批提示，命令以用户权限运行。README 自称在弱模型上效果不如传统 harness，建议搭配前沿模型使用。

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

- 单一 bash 工具加约 200 词提示词，由模型自行决定策略、工具与超时
- 模型在运行时自行管理上下文，自动压缩默认关闭
- 桌面应用（beta）、浏览器界面与终端三种界面共享会话
- freehand -p 提供非交互 headless 执行，适配基准评测

## 适用场景

- 在终端里让前沿模型直接完成编码与系统任务
- 通过 headless 模式运行 agent 基准评测
- 在浏览器或桌面应用中继续同一 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: **An agent harness that leaves the decisions to the model.**
> L21: Freehand gives a frontier model a runtime description of about 200 words, one `bash` tool, and control over its own
> L163: `freehand acp` also exposes the same agent over ACP v1 for editors and other local clients.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/FreeHand 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 16990
    line [950, 1701, 2458, 3388, 6184, 9395, 9981, 10611, 11043, 11446, 12057, 12386, 12948, 13332, 13619, 13823, 14047, 14195, 14379, 14527, 14637, 14791, 14870, 15404, 15532, 15532]
```

2026-12-04 950 → 2027-01-02 15,532（+14,582）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `33ba7eb5254d` · [字段定义](../../DATASET.md)*
