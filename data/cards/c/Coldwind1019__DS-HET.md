# Coldwind1019/DS-HET

⭐ 3 · Java · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Coldwind1019/DS-HET) · [官网](https://github.com/Coldwind1019/DS-HET/releases) · 个人维护 · 中文 README

**在 Android 手机本地运行 DeepSeek Harness 的 AI 终端应用**

Android 应用，内置 proot Ubuntu 容器与 Node.js 运行时，在本机运行 `dsh web` 并通过 WebView 打开 127.0.0.1 界面，使 DeepSeek Harness 无需电脑或远程服务器即可在手机上运行。通过 Shizuku 为 agent 提供 shell 权限（截屏、点击、系统命令），通过 Dhizuku 提供 Device Owner 级能力，内置 ADB 可控制其他 Android 设备，另含手机内编译 APK 的构建工具链、会话分享三档（最高档为远控）与插件自动释放机制。仓库不含签名密钥、DSH 运行时 tarball 与 Shizuku server 二进制，构建需自行准备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 proot Ubuntu + Node.js，手机本地运行 `dsh web`，无需电脑或远程服务器
- Shizuku/Dhizuku 集成：agent 获得 shell 级命令、截屏、点击等设备控制能力
- 内置 ADB（android-tools-adb 34.x），支持无线调试配对并控制其他设备
- 会话分享三档：仅查看 / 工作区修改 / 完全权限（远控）

## 适用场景

- 在没有电脑的情况下让 DeepSeek Harness 的 agent 直接操作我的手机
- 用一台 Android 设备通过 ADB 控制另一台 Android 设备
- 把会话以远控权限分享给可信观众协助调试

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: **在 Android 手机上本地运行 DeepSeek Harness 的独立版应用**（无需电脑、无需远程服务器）。
> L11: - 内置 **proot Ubuntu 容器** + Node.js 运行时，手机上直接跑 `dsh web`
> L13: - 集成 **Shizuku**：让 DSH 里的 agent 获得 shell 权限（截屏、点击、系统命令）

## 星数曲线

```mermaid
xychart-beta
    title "Coldwind1019/DS-HET 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7e25aaf3aabd` · [字段定义](../../DATASET.md)*
