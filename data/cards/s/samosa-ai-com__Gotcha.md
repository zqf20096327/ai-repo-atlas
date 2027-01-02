# samosa-ai-com/Gotcha

⭐ 35 · Kotlin · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/samosa-ai-com/Gotcha) · [官网](https://samosa-ai.com/gotcha) · 组织维护

**Android 端全离线 AI 副驾：自然语言转为真实设备操作**

面向 Android 11+ 的开源 AI 副驾应用：LLM 读取用户请求与实时设备上下文，从 100+ 设备控制工具（通话、短信、日历、文件、终端、屏幕自动化等）中选择并执行真实操作。支持 Monitor（只读检查）与 Operator（完整执行）两种模式，带悬浮语音球、屏幕圈选问答、App 技能注入与 Termux Linux shell 集成。安全机制包括能力分级、敏感操作确认门、命令拒绝列表与审计日志。模型可自带 API key（OpenAI 兼容端点）或登录 Samosa AI，key 加密存于设备且不同步。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 100+ 设备控制工具，Monitor/Operator 两种模式可切换
- 支持任意 OpenAI 兼容 /chat/completions 端点或本地 llama.cpp/LM Studio/Ollama 服务器
- 悬浮球语音通话、屏幕圈选提取与多模态截图理解
- 能力分级、确认门、拒绝列表与追加式审计日志

## 适用场景

- 用一句话发短信、清理存储或查询屏幕内容
- 通过语音对话操控手机完成日常操作
- 接入自建本地模型服务器做离线设备控制

## 场景标签

`AI 助手` `GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L17: Say *"text mom I'm running late"*, *"free up some space"*, or *"what's on my screen?"*. An LLM reads your request p
> L58: * **🏠 Local & cloud AI** — any OpenAI-compatible `/chat/completions` endpoint with tool calling, or Samosa AI for f

## 星数曲线

```mermaid
xychart-beta
    title "samosa-ai-com/Gotcha 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 27 --> 36
    line [28, 30, 31, 32, 33, 34, 35, 35]
```

2026-12-04 28 → 2027-01-02 35（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `dc61d967f44a` · [字段定义](../../DATASET.md)*
