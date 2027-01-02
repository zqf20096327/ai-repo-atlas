# shenhao-stu/GAgent

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/shenhao-stu/GAgent) · [官网](https://gaagent.ai/) · 个人维护 · 中文 README

**运行在手机上的自进化 Android/iOS 自主 agent 应用**

将 GenericAgent 的自主 agent 设计带到 Android 与 iOS：用户给定目标后，agent 在设备本地运行循环，通过屏幕观察（OCR/ReplayKit）、可执行 Python、文件操作、自 ADB 与 ESP32-S3 BLE HID 模拟触控来操作手机，并将验证过的经验存为可复用程序。模型端点由用户自带（BYOK），普通使用无需电脑、root、Shizuku 或 Docker。发布为 prerelease 预览版；iOS 需 Mac+Xcode 自签名部署，免费证书约 7 天需重签。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 屏幕观察→执行→验证→保存程序的 agent 循环，经验跨会话复用
- iOS 通过 ReplayKit+Apple Vision OCR 与 ESP32-S3 BLE HID 实现免越狱触控
- 本地 OCR+可选 YOLOv8n 定位 21 类 Android UI 控件；自 ADB 无需 Shizuku
- 本地语音输入（sherpa-onnx / Apple SFSpeechRecognizer）与 PC Link 跨设备会话

## 适用场景

- 让 agent 在手机上自动完成 GUI 操作任务（如检索、排序、读屏）
- 在 iOS 上通过 ESP32-S3 硬件桥控制 iPhone 完成设置检查等任务
- 把验证过的操作流程沉淀为可复用程序供后续任务调用
- 与桌面 GenericAgent Hub 配对做跨设备会话

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L10: **GAgent brings GenericAgent's minimal, self-evolving autonomous-agent design to both Android and iOS.**
> L11: Give it a goal: it can observe the screen, write and execute Python on the device, work with local files, connect t
> L110: |👁️ **Android Local OCR + optional YOLOv8n**|Read text and locate 21 classes of Android UI controls locally; ask a

## 星数曲线

```mermaid
xychart-beta
    title "shenhao-stu/GAgent 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-22", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 16
    line [12, 13, 14, 15, 15]
```

2026-12-03 12 → 2027-01-02 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `2c14e78773f8` · [字段定义](../../DATASET.md)*
