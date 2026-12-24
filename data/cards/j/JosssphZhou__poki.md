# JosssphZhou/poki

⭐ 2,930 · Swift · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/JosssphZhou/poki) · [官网](https://poki.bot) · 个人维护 · 中文 README

**在 iPhone 上直接操作的 GUI agent 应用，代用户点击输入滑动**

开源 iOS agent 应用，安装后独立运行在 iPhone 上，读取屏幕并在真实应用中执行点击、输入、滚动等操作，用于自动化点外卖、查天气、建笔记等日常任务。操作模型由用户自带账号（ChatGPT Plus/Pro 登录或各家 API key）。安装需从 Mac/Windows PC 通过编码 agent 或安装器一次性完成，并启用开发者模式、外部连接回环与 7 天签名续期；支付、删除、Wallet 等操作会暂停等待用户确认。许可证为 AGPL-3.0-only。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行于 iPhone 本机，无需常驻电脑即可自动化真实应用
- 支持 ChatGPT Plus/Pro 登录及 Anthropic/OpenAI/Gemini/DeepSeek/OpenRouter 等 API key
- 支付、删除、Wallet 操作强制人工确认；支持保存技能一键/语音调用
- 提供 macOS .dmg 与 Windows .exe 安装器，也可经 Xcode 源码构建签名

## 适用场景

- 用聊天或 Siri 让 agent 代办手机上的日常任务
- 把重复操作保存为技能，从主屏或语音一键启动
- 免电脑在 iPhone 上跨应用查找信息、建笔记

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L23: Poki is an open-source iPhone agent that operates your entire iPhone for you. The Poki app runs directly on your iP
> L48: 2. **Connect and add your model account.** Accept **Trust**, turn on Developer Mode and Automation Mode when iOS as

## 星数曲线

```mermaid
xychart-beta
    title "JosssphZhou/poki 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1787 --> 3013
    line [1889, 2075, 2141, 2197, 2217, 2303, 2381, 2423, 2453, 2468, 2475, 2483, 2498, 2531, 2557, 2573, 2580, 2586, 2595, 2598, 2613, 2743, 2834, 2861, 2889, 2901, 2911]
```

2026-11-25 1,889 → 2026-12-24 2,911（+1,022）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7efba525890e` · [字段定义](../../DATASET.md)*
