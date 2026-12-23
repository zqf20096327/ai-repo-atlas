# chongyangzhang92-hub/codex-go

⭐ 151 · Kotlin · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/chongyangzhang92-hub/codex-go) · [官网](https://solnext.app/) · 个人维护 · 中文 README

**把 Codex CLI 与跨应用自动化代理带到手机上的 Android/iOS/鸿蒙客户端**

独立开发的移动端 AI 代理应用：Android 端内置 Skydive 类虚拟屏引擎（1–4 个隔离后台虚拟屏），可执行语音驱动的多步跨应用自动化任务，同时提供 Dot 云电脑伴侣、设备内自编译源码（可自行补丁并重编 APK）与内置免费试用额度；支持 BYOK 接入 DeepSeek、Claude、Gemini、Qwen、OpenAI API、本地模型及官方 ChatGPT 登录。iOS 与鸿蒙版暂不支持虚拟屏任务，仅提供低延迟多协议编码/推理。Android 提供 APK 安装包，iOS 通过侧载 .ipa 安装，鸿蒙 NEXT 需 DevEco Studio 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Android 端 1–4 个隔离后台虚拟屏执行跨应用自动化任务，无需 root
- APK 内置完整可编译源码与设备内自构建脚本，可在手机上补丁并重编译自身
- BYOK 支持多模型接入，附带内置免费试用额度（宣称 ~709ms TTFT，最高 268.6 tok/s）
- 跨平台分发：Android APK、iOS .ipa（AltStore/SideStore 等侧载）、鸿蒙 ArkTS 源码

## 适用场景

- 在手机上用语音让 AI 代理执行跨应用的多步任务
- 没有 ChatGPT 订阅时用自己的 API key 驱动移动端代理
- 让设备端代理自行诊断、修改并重新编译应用
- 在 iOS/鸿蒙设备上使用低延迟多协议编码与推理客户端

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L15: **Bring Codex to your phone — now across Android, native iOS (SwiftUI · `.ipa`), and native HarmonyOS NEXT (ArkTS).
> L20: > - **No Account Lock-In, True Real-Time Piloting**: Speak naturally, interrupt or redirect anytime, and run contin
> L44: |**All-in-One Mobile Agent**|Single-purpose wrapper|Full **on-device Codex CLI**, **Dot cloud-computer companion**,

## 星数曲线

```mermaid
xychart-beta
    title "chongyangzhang92-hub/codex-go 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 135 --> 152
    line [136, 137, 141, 150, 151]
```

2026-12-18 136 → 2026-12-23 151（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `fcf7c46ef534` · [字段定义](../../DATASET.md)*
