# kevinbadi/firedive

⭐ 17 · Swift · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/kevinbadi/firedive) · 个人维护

**语音操控 iPhone 自动点击的助手实验项目**

Firedive 在 iPhone 上部署名为 Jarvis 的语音助手：Apple 语音识别转文字后，将屏幕截图与编号元素列表发给 Gemma 4（经 Ollama），模型返回 tap/type 等操作步骤，由 Firedive Hands 执行点击与输入，并循环执行直到完成。需 Mac + Xcode 侧载安装，不经 App Store；支持 OpenRouter 换模型、Soniox 实时转录，以及 iPhone 本机运行 Gemma 4 E2B 的未完成测试。README 自述为实验品，会出错，需要用户盯着操作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语音指令→屏幕读取→模型输出步骤→自动点击的完整循环
- Ollama 通道运行 Gemma 4 31B，失败时 MiniMax 接管
- 发送/发帖/支付/删除操作前给 3 秒取消窗口
- iPhone 本机 Gemma 4 E2B 离线测试（尚未控制手机）

## 适用场景

- 用语音让手机打开应用并完成搜索等操作
- 尝试把 Gemma 模型跑在 iPhone 本机做推理实验

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: Firedive puts an assistant called **Jarvis** on your iPhone. Jarvis opens the app, finds the search bar, types and 
> L98: 1. Apple's speech recognition turns your voice into text.
> L100: 3. Gemma 4 (31B, on Ollama) answers with steps such as `tap 12` or `type "Jensen Huang"`. MiniMax, also on Ollama,

## 星数曲线

```mermaid
xychart-beta
    title "kevinbadi/firedive 星数(近 5 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 8 --> 18
    line [9, 13, 15, 17, 17]
```

2026-12-25 9 → 2026-12-31 17（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `8ec2745c0085` · [字段定义](../../DATASET.md)*
