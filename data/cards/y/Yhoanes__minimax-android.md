# Yhoanes/minimax-android

⭐ 5 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/Yhoanes/minimax-android) · [官网](https://yhoanes.github.io/minimax-android/) · 个人维护

**MiniMax Code 桌面版 Agentic IDE 的原生 ARM64 Android 移植**

将官方 MiniMax Code Desktop agentic 环境（@mmx-agent/electron v3.1.23 + @mavis/local-runtime-v2 + Next.js /archon 工作台）移植为独立的 arm64-v8a Android 应用，通过内核 execve() 直接在应用私有沙箱内运行完整主进程、SQLite WAL 状态引擎、PTY 复用器与 MCP 插件宿主，不依赖 PRoot/QEMU/Termux。首启由 Rust+Zstd bootstrap 引擎从 APK 内流式供给 glibc 2.44 + Node.js v24 运行时与 Bionic CLI 工具链，内置 17 个原生 ARM64 Rust MCP 插件市场与 RSA-4096 OTA。面向希望在 Android 平板/手机上使用该 agentic IDE 的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零 PRoot/Termux：主进程经 Linux 内核 execve() 直接在 Android 私有沙箱执行
- 原生 Rust Zstd 零拷贝 mmap bootstrap，供给 ARM64 glibc + Node.js 运行时
- 17 个原生 ARM64 Rust MCP 插件市场，一键安装 + SHA-256 校验
- Android Keystore AES-256-GCM 密封凭据与 RSA-4096 GitHub Releases OTA

## 适用场景

- 在 Android 平板/手机上使用 MiniMax Code agentic IDE 编写全栈应用与文档
- 在设备上直接进行 ELF/APK 逆向与安全审计（Ghidra/ARTEX 插件）
- 无需 PC 在设备端完成无线调试、视频剪辑与 3D 场景生成

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L27: **MiniMax Code for Android** is a standalone, native `arm64-v8a` Android port of the official **MiniMax Code Deskto
> L44: |**Native 17-Plugin ARM64 Marketplace**|`android-arm64-marketplace.mjs` hooks directly into `PluginDesktopFacade.pr

## 星数曲线

```mermaid
xychart-beta
    title "Yhoanes/minimax-android 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-20", "2026-12-22", "2026-12-26"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-12 3 → 2026-12-26 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `cdd69b352527` · [字段定义](../../DATASET.md)*
