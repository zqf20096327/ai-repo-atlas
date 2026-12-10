# hcchengithub/peforth

⭐ 37 · Python · 推送 2026-12-09 · [GitHub](https://github.com/hcchengithub/peforth) · [官网](https://hcchengithub.github.io/peforth/) · 个人维护

**AI 驱动的 Forth 编程环境：用对话生成并运行 Forth 代码**

由 Python 承载的 Forth REPL 环境，v2 转为纯 Forth 驱动架构：无外部依赖的微内核 projectk.py、9 行引导 main.py、双模式 REPL（chat> 对话模式与 > Forth 模式）。内置 AI 助手，对话答案流式输出到终端，Forth 代码执行委托给专用词；词级安全机制通过 safe=True 注解控制，仅不安全词触发交互式审批。提供 SQLite 诊断事件追踪、实时监控命令与 5 分钟无进展看门狗告警。需 Python 3.10+、Git，AI 功能需 OpenAI 兼容 API key（可选）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- chat> 对话模式与 > Forth 模式双模式 REPL，Forth 模式内可用 ai: 直接提问
- 词级安全：仅带 unsafe 注解的词触发交互式审批流程
- providers.yaml 多提供商配置，可用 /provider 命令动态切换
- SQLite 诊断库 + 终端实时事件监控 + 看门狗超时告警

## 适用场景

- 用自然语言让 AI 生成 Forth 代码并在同一会话中执行
- 交互式学习/实验 Forth 编程
- 需要审批流与事件日志的 AI 辅助编程环境

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: **peforth is an AI-first Forth programming environment hosted by Python.**
> L10: - **Forth-Level REPL (`repl.f`)**: Multiline interactive input accumulation and dual-mode switching (`chat>` and `>
> L12: - **Integrated AI Assistant**: Conversational answers stream directly to the terminal; Forth code execution is dele

## 星数曲线

```mermaid
xychart-beta
    title "hcchengithub/peforth 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-11-11 37 → 2026-12-10 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b54f18762a37` · [字段定义](../../DATASET.md)*
