# zeeekh35k/call-recorder

⭐ 154 · Kotlin · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/zeeekh35k/call-recorder) · [官网](https://zeeekh35k.github.io/call-recorder/) · 个人维护 · 中文 README

**免 root 的 Android 通话录音 App（Shizuku/ADB 授权）**

Android 通话录音应用：通过 Shizuku 或 ADB 授权获取系统能力抓取通话音频，无需 root。提供按日期/联系人自动命名、WAV 导出、可选保留/清理策略、通话列表与详情页。构建需 Android SDK 与 JDK 17，通过 gradlew 命令生成 APK；使用时需安装 App 并按引导开启 Shizuku 或经 ADB 授权，授予录音与通知权限后通电自动录音。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Shizuku / ADB 录音，无需 root
- 按日期 / 联系人自动命名录音文件
- 支持导出 WAV
- 提供可选保留/清理策略与通话列表、详情页

## 适用场景

- 在未 root 的 Android 手机上录制通话
- 按联系人整理并导出通话录音文件
- 对通话录音设置自动保留或清理策略

## 场景标签

 · 领域:Android 工具/系统工具

## 证据(README 行号)

> L14: Android 通话录音 App：用 Shizuku 或 ADB 权限抓取通话音频（`CAPTURE_AUDIO_OUTPUT` 等系统能力），**不需要 root**。
> L31: ./gradlew :app:assembleDebug

## 星数曲线

```mermaid
xychart-beta
    title "zeeekh35k/call-recorder 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 153 --> 155
    line [154, 154]
```

2026-12-30 154 → 2027-01-01 154（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `ae9d55fa291a` · [字段定义](../../DATASET.md)*
