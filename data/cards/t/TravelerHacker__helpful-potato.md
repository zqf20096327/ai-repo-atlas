# TravelerHacker/helpful-potato

⭐ 3 · Python · NOASSERTION · 推送 2026-11-02 · [GitHub](https://github.com/TravelerHacker/helpful-potato) · 个人维护

**把退役 Android 手机变成 AI agent 操作真实电脑的手和眼**

一套 host 端 Python CLI 加 Android 应用：手机伪装成蓝牙/USB 键鼠（HID）并用后置摄像头拍摄目标电脑屏幕，AI agent 通过 adb 驱动 hid.py/look.py 实现「拍照→视觉 LLM 选动作→键鼠执行」的循环。目标电脑无需安装任何软件，支持 --dry-run/--confirm 安全模式与 --max-steps。提供 12 个视觉模型 provider 适配器（纯标准库 HTTP 实现），APK 用自带 build.sh 构建而非 Gradle。明确为防御性公开（defensive publication），许可为非商业。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 手机经 BluetoothHidDevice 或 CH9329 线缆充当键鼠，摄像头充当眼睛，目标机器零安装
- agent.py 闭环：拍照→视觉 LLM 输出 JSON 动作→HID 执行，支持 dry-run 与逐动作确认
- 适配 OpenAI/Anthropic/Gemini/Bedrock/OpenRouter/Ollama 等 12 个 provider，本地可走 Ollama 或 OpenAI 兼容端点
- APK 用纯 Java 源码 + build.sh 构建，含单元测试与技术披露文档

## 适用场景

- 让 AI agent 在真实电脑上打开应用、点击按钮、输入文字
- 在 BIOS/登录界面等无法装软件的机器上做自动化操作
- 用旧手机和本地模型搭建不联网的 agent 操作链路

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: Here's the pitch: an unrooted Android phone pretends to be a keyboard and mouse (over Bluetooth or a USB cable) and
> L36: So the potato has hands and eyes. A brain would be nice too. `agent.py` runs the loop for you: snap a camera frame,

## 星数曲线

```mermaid
xychart-beta
    title "TravelerHacker/helpful-potato 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-03"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-03 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `07d2c12e83dd` · [字段定义](../../DATASET.md)*
