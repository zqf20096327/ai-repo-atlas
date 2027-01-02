# Zar-Manah/opencode-android-apk

⭐ 39 · Java · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/Zar-Manah/opencode-android-apk) · [官网](https://github.com/Zar-Manah/opencode-android-apk/releases/latest) · 个人维护

**在 Android 手机本地运行 OpenCode 编码代理的非官方移植**

将官方 OpenCode（Rune）wasm/WebGPU 客户端与本地 arm64-v8a v2.5.1 引擎打包为 Android APK，无需 root。通过直接用户态动态链接器原生执行 musl 二进制，避开 PRoot；预置 OpenJDK 21、Android SDK 与 Gradle，使代理可在设备上脚手架、编译并签名 APK，再经系统 PackageInstaller 安装。另提供原生语音听写、持久化记忆、屏幕截图与包桥接命令，支持存储空间权限授予流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本机原生执行 arm64-v8a OpenCode 引擎，无需 PRoot 与 root
- 预置 OpenJDK 21 + Android SDK + Gradle，可在设备上编译并签名 APK
- 原生语音听写与持久化会话恢复
- pc 桥接 CLI 提供截图、启动应用、安装 APK、提醒等命令

## 适用场景

- 在没有电脑时用手机让 AI 代理编写并构建 Android 应用
- 在移动设备上运行 OpenCode 编码代理并与本地设备交互
- 离线环境下进行 Android 工程的编译与安装验证

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: > **Unofficial Android APK Port & Native Toolchain Wrapper** for **OpenCode (Rune)** — the current official wasm/We
> L77: - **Official OpenCode (Rune) Frontend**: Fullscreen Android WebView hosting the compiled **OpenCode (Rune)** client
> L96: - **Bundled Native Toolchain**: Pre-packaged **OpenJDK 21** (`java`, `javac`, `keytool`, `jar`), **Android SDK** (`

## 星数曲线

```mermaid
xychart-beta
    title "Zar-Manah/opencode-android-apk 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-19", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 35
    line [17, 18, 19, 20, 21, 12, 26, 28, 30, 33, 33]
```

2026-11-02 17 → 2027-01-02 33（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e7d4788fcacd` · [字段定义](../../DATASET.md)*
