# 1Alcazer/opencode-rune-android

⭐ 3 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/1Alcazer/opencode-rune-android) · [官网](https://github.com/1Alcazer/opencode-rune-android/releases/latest) · 个人维护

**OpenCode 编程代理客户端的 Android ARM64 原生移植**

将 OpenCode（Rust 重写的桌面版编程代理客户端）移植到 Android ARM64：打包为 16KB 对齐的 APK，内置 Bun 1.4.5 运行时、Zstd 压缩引擎、ripgrep、adb 与 busybox，支持 Android 8–16（minSdk 26）。通过 Shizuku binder IPC 与无线调试实现无 root 设备控制，并包含回环密码同步、限制明文流量等安全配置。桌面版另提供 macOS/Windows/Linux 安装包与源码运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 原生 ARM64 APK（约 99.96 MiB），支持 Android 8–16，16KB ELF 对齐
- 打包 OpenCode 2.6.6 与 Bun 1.4.5 运行时及 ripgrep、adb、busybox
- Shizuku v11–v13 binder IPC 与按需无线调试的无 root 设备控制
- 回环-only 网络配置、256-bit Bearer 认证与 CrashRecorder

## 适用场景

- 在 Android 手机或平板上运行 OpenCode 编程代理客户端
- 无 root 环境下通过 Shizuku 对设备进行控制操作
- 自行从源码构建或参与 OpenCode Rune 桌面版开发

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  OpenCode (Rune) — Native Android ARM64
> L25:  OpenCode Desktop, rewritten from scratch in Rust on Rune.

## 星数曲线

```mermaid
xychart-beta
    title "1Alcazer/opencode-rune-android 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e19d55d754a5` · [字段定义](../../DATASET.md)*
