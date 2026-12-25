# hcchengithub/peforth

⭐ 37 · Python · 推送 2026-12-24 · [GitHub](https://github.com/hcchengithub/peforth) · [官网](https://hcchengithub.github.io/peforth/) · 个人维护 · 中文 README

**AI 驱动的 Forth 编程环境：对话让 AI 写 Forth 代码**

由 Python 托管的 AI-first Forth 编程环境。v2 起采用纯 Forth 驱动架构：9 行引导程序 main.py、零外部依赖的 projectk.py 微内核（仅 2 个种子词）、Forth 级 REPL 支持 chat> 与 > 双模式切换。AI 助手回答流式输出到终端，Forth 代码执行委托给 peforth_run_forth；词汇表词带 safe=True 安全注解，不安全词触发交互式审批。内置 SQLite 诊断与 watchdog 监控。需 Python 3.10+、Git，API key 仅 AI 功能需要。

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

- chat>/> 双模式 REPL，对话直接驱动 Forth 代码执行
- 零依赖微内核 projectk.py，仅 2 个种子词（code/end-code）
- 词汇表安全注解：仅不安全词触发审批流程
- SQLite 诊断事件追踪与 watchdog 5 分钟无进展告警

## 适用场景

- 通过自然语言让 AI 编写并执行 Forth 代码
- 探索 Forth–Python 桥接编程
- 需要可监控、可诊断的 AI 辅助开发环境

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **peforth is an AI-first Forth programming environment hosted by Python.**
> L21: - **Integrated AI Assistant**: Conversational answers stream directly to the terminal; Forth code execution is dele

## 星数曲线

```mermaid
xychart-beta
    title "hcchengithub/peforth 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-11-26 37 → 2026-12-25 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3ed6b4af1202` · [字段定义](../../DATASET.md)*
