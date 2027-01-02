# tamtom/phonedive

⭐ 84 · Swift · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/tamtom/phonedive) · [官网](https://omartamimi.com/tools/phonedive/?lang=en) · 个人维护

**Android/iOS 语音与视觉实时手机操控助手**

开源的 Android/iPhone 手机操控应用：用语音或文字下达指令，AI 读取屏幕内容并代为点击、输入、校验结果，操作过程可视化且可随时中断。支持 Gemini Live、OpenAI Realtime、ChatGPT、DeepSeek、OpenRouter、Claude Code 等 8 种 AI 接入方式，各自走不同的 API/授权路径。敏感步骤前请求确认；API key 存于 Android Keystore/iOS Keychain。Android 提供 APK 或 gradlew 源码构建，iPhone 走 TestFlight 或 Xcode 脚本构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时语音+屏幕帧输入，全双工对话式操控（Gemini Live/OpenAI Realtime）
- 本地即时命令（Stop/wait/continue 等）不经 AI 调用直接执行
- 屏幕视觉采用 Accessibility tree/OCR + Set-of-Marks 标注
- API key 与 OAuth token 仅存设备本地（Keystore/Keychain，AES-GCM）

## 适用场景

- 用语音让手机自动打开设置并切换深色主题
- 在第三方应用里代为点击、输入并核对结果
- 免提场景下通过唤醒词和 PTT 控制手机

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L2:  Say it or type it. PhoneDive does it on your phone.
> L21:  Your choice of AI. Skydive, Gemini, ChatGPT, OpenAI Realtime, DeepSeek, OpenRouter or Claude.
> L55: |**Screen Vision**|Accessibility tree + API 34+ screenshots + Set-of-Marks (`#N`) + split-screen awareness|On-devic

## 星数曲线

```mermaid
xychart-beta
    title "tamtom/phonedive 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 39 --> 79
    line [42, 61, 76, 76]
```

2026-12-30 42 → 2027-01-02 76（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `49d2164ebff9` · [字段定义](../../DATASET.md)*
