# iamsaipreetham/line

⭐ 88 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/iamsaipreetham/line) · [官网](https://iamsaipreetham.github.io/line/) · 个人维护

**开源语音代理：跨 Windows/Android 设备语音操控电脑**

自称 ChatGPT Skydive（macOS 限定）的开源替代，面向 Windows 10/11 与 Android 用户。用户以"Hey Line"语音指令打开、排列、移动窗口与应用，同一句话可下发到手机。机制上分两层：开窗/排列/计算等指令由纯规则处理（2-4 秒，无模型调用），开放式请求交给语言模型。需用户自填 API key（OpenAI、Sarvam、Tavily 等，或任意 OpenAI 兼容服务器）；无 key 时规则类指令仍可用。数据留在本机，发送消息或付款前需用户确认。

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

- 语音一句话打开多个应用并自动四分排列（约 2 秒）
- 规则指令无模型调用，开放式请求走语言模型的双层处理
- 支持 OpenAI 兼容模型服务器（OpenRouter、Groq、vLLM、LM Studio）
- 自托管运行，key 仅存本机，发送/付款需显式确认

## 适用场景

- 用语音快速打开并排列多个工作窗口
- 一句话同时操控 PC 和 Android 手机上的应用
- 在 Windows 上使用 Skydive 式语音代理并保持数据本机存储

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Line is an open-source, Skydive-style voice agent for your Windows PC and your Android phone** (an alternative to 
> L43: Chain as many as you like in one breath: *"open YouTube, GitHub and Maps, open the calculator and search 30 plus 44

## 星数曲线

```mermaid
xychart-beta
    title "iamsaipreetham/line 星数(近 6 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 81 --> 89
    line [82, 83, 84, 85, 88, 88]
```

2026-12-27 82 → 2027-01-02 88（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b3bc680b7c4d` · [字段定义](../../DATASET.md)*
