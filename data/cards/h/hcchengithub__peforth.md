# hcchengithub/peforth

⭐ 37 · Python · 推送 2026-12-19 · [GitHub](https://github.com/hcchengithub/peforth) · [官网](https://hcchengithub.github.io/peforth/) · 个人维护

**AI 优先的 Forth 编程环境：对话生成 Forth 代码并在 REPL 执行**

由 Python 承载的 Forth 编程环境，v2 转为纯 Forth 驱动架构：9 行引导脚本 main.py、零依赖微内核 projectk.py（仅 2 个种子词）、带 chat> 与 > 双模式切换的 Forth REPL。AI 部分内置对话助手，回答流式输出到终端，Forth 代码执行委托给 peforth_run_forth；词级安全机制按 safe=True 标注词表，不安全词触发交互式审批流程；SQLite 记录诊断事件并配终端实时监控与 watchdog 监督。支持 Ubuntu/WSL 与 Windows 独立运行时，AI 聊天需可选的 OpenAI 兼容 API key。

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

- chat> 与 > 双模式 REPL，Forth 模式下可用 ai:/aside: 直接向 AI 提问
- 词级安全：带 safe=True 标注的词表，不安全词触发交互审批流程
- SQLite 诊断事件追踪，配套终端 emoji 实时监控与 5 分钟无进展的 watchdog 提醒
- providers.yaml 多供应商配置，可用 /model 命令动态切换模型

## 适用场景

- 用自然语言让 AI 生成 Forth 代码并在同一 REPL 中运行
- 在受管控的企业网络中配置多个 OpenAI 兼容模型供应商
- 通过诊断监控观察 AI 会话的 HTTP/SSE/工具调用事件流

## 场景标签

`代码生成` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L3: **peforth is an AI-first Forth programming environment hosted by Python.**
> L12: - **Integrated AI Assistant**: Conversational answers stream directly to the terminal; Forth code execution is dele
> L30: - An OpenAI-compatible API key (optional; only needed for AI chat and pair programming)

## 星数曲线

```mermaid
xychart-beta
    title "hcchengithub/peforth 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-11-22 37 → 2026-12-21 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3144a988aee5` · [字段定义](../../DATASET.md)*
