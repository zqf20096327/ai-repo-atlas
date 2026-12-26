# lancelin111/open-skydive

⭐ 3 · Swift · MIT · 推送 2026-12-17 · [GitHub](https://github.com/lancelin111/open-skydive) · 个人维护 · 中文 README

**开源 macOS 实时 computer-use 栈：低延迟语音驱动电脑操作**

由三部分组成：基于 Freefall 的原生 Swift 6 macOS 客户端（四种执行模式：Dry-run/Background/Drive/Guide）、自建的 Skydive-Cloud 低延迟云端控制引擎（Wake 触发的视觉 KV 预填充、Micro-DSL 单行指令流、亚毫秒 Guardian 安全拦截）、本地 MCP 服务器。面向使用消费级 GPU 的 macOS 用户，接入任何 OpenAI/Anthropic 兼容的流式视觉模型即可运行；README 声称 Qwen4-35B-A3B 下中位首动作延迟 93.9 ms。要求 macOS 14+、Xcode 命令行工具、Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Wake 触发的视觉 KV 前缀预填充，README 称 KV 命中率 96%
- Micro-DSL 单行指令流式输出，替代冗长 JSON 工具调用
- 0.012 ms 确定性 Guardian 安全规则，拦截密码框与破坏性命令
- 内置 SFSpeechRecognizer 本地语音识别与硬件 Barge-In 中断

## 适用场景

- 用语音或快捷键让 AI 实时操作我的 Mac
- 在自己的消费级 GPU 上跑低延迟 GUI agent
- 通过 MCP 把 computer-use 能力接入其他工具

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L12:  Sub-100ms open-source real-time computer use for macOS. Talk, it acts. Touch your mouse, it yields.
> L20: Open-Skydive pairs **Freefall**'s native macOS Swift client with a purpose-built, ultra-low-latency cloud control e
> L100: `skydive-cloud` speaks standard **OpenAI and Anthropic SSE streaming APIs**. Our sub-100ms benchmark runs on **con

## 星数曲线

```mermaid
xychart-beta
    title "lancelin111/open-skydive 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d5931eaed32b` · [字段定义](../../DATASET.md)*
