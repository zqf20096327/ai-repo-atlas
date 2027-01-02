# amshivang/swoop-android

⭐ 3 · Kotlin · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/amshivang/swoop-android) · 个人维护

**让 Muse 通过语音与无障碍服务替你操作安卓手机**

一个 Android 应用：连接用户自有的 Muse VM（Muse Gadget SDK 协议，Noise XX over WebSocket），注册 phone.* 工具；通过 Accessibility Service 读取屏幕树、截屏并执行点按、滚动、输入、启动应用（无需 root 或 OCR）。语音、屏幕树与截图仅发送到用户自己的 Muse VM，配对凭据留在手机上；含 64x64 悬浮头像、PayPay 打开时自动停止、应用黑名单与暂停控制。支持 APK 侧载或源码构建，需 Android 8.0+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Muse Gadget SDK 协议（Noise XX over WebSocket）连接自有 Muse VM
- 经 Android Accessibility 执行点按、滚动、输入与启动应用，无需 root 与 OCR
- 提供 64x64 纯 Kotlin 悬浮头像与可选语音回复
- 附 Windows/macOS 配对应用，扫码完成 gadget 配对

## 适用场景

- 用语音让 AI 代为点按、输入并完成手机操作
- 无 root 环境下自动化日常手机流程
- 隐私敏感场景下限制特定应用的 AI 访问

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: An Android app that lets you talk to Muse and have Muse operate your phone through an Accessibility Service. It conn
> L12: - Reads the screen tree, captures screenshots, taps, scrolls, types, and launches apps through Android Accessibilit

## 星数曲线

```mermaid
xychart-beta
    title "amshivang/swoop-android 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5f1b50b603fa` · [字段定义](../../DATASET.md)*
