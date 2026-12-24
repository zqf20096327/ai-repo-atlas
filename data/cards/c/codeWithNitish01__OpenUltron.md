# codeWithNitish01/OpenUltron

⭐ 3,462 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/codeWithNitish01/OpenUltron) · 个人维护

**Windows/Android 语音助手：对话并用 Pilot 代为操作设备**

面向 Windows 10/11 与 Android 的开源语音助手，基于 Stanford 的 OpenJarvis 构建。用户可通过语音或文字提问，或启用 Pilot 模式让 AI 控制鼠标/触屏完成应用操作；在发帖、发送、购买、删除等风险动作前需用户确认。支持三种思考方式：链接 PC、OpenRouter/NVIDIA/Google 免费密钥、手机端 Gemma 离线模型；语音唤醒词、语音识别与 Voice ID 离线运行。桌面端通过 uv+Node.js 从源码安装，Android 提供 APK 测试版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Pilot 模式代为点击、滚动、输入，风险动作前询问 Yes/No
- 语音唤醒词、离线语音识别与 Voice ID（仅响应机主声音）
- 三种运行方式：PC 联动、免费 API 密钥、手机端 Gemma 离线
- PC 与手机经 Tailscale QR 码链接，共享对话历史

## 适用场景

- 语音问天气、日程、邮件，让助手朗读与起草
- 让 Pilot 代为操作 Windows 应用或 Android 屏幕（如发帖、点赞）
- 无网络环境下用本地模型维持语音助手功能
- 用摄像头识别菜单翻译、物品问答或卡路里估算

## 场景标签

`语音 Agent` `AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: ### One free, open-source assistant for Windows and Android. Ask it anything out loud, or switch on **Pilot** and it
> L94: - **Three ways to think.** Your PC's brain, free keys from OpenRouter, NVIDIA or Google, or Google's Gemma on the p
> L116: |Works without internet|Not stated|**The voice assistant does** (local model). Pilot needs a model to plan clicks.

## 星数曲线

```mermaid
xychart-beta
    title "codeWithNitish01/OpenUltron 星数(近 19 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 3807
    line [4, 8, 10, 12, 13, 18, 47, 83, 159, 232, 367, 645, 1157, 1478, 1866, 2249, 2683, 3064, 3462]
```

2026-12-02 4 → 2026-12-24 3,462（+3,458）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `16a1ac96c7c2` · [字段定义](../../DATASET.md)*
