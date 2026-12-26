# Yhoanes/kimi-android

⭐ 4 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/Yhoanes/kimi-android) · [官网](https://yhoanes.github.io/kimi-android/) · 个人维护

**在 Android ARM64 上本地运行 Kimi Code 自主编程代理工作台**

将 Moonshot AI 的 Kimi Code（kap-server + agent-core-v2 + Vue 3 桌面 UI）打包为 75 MB 原生 ARM64 APK，通过 Linux 内核 execve() 与 Rust+Zstd JNI 引导在手机上直接执行，内嵌 Node.js v24 LTS 与 Bionic 用户空间，不依赖 PRoot/Termux/Electron。功能覆盖多项目工作区、交互式审批、子代理、xterm.js PTY 终端、ARM64 MCP 插件市场与 GitHub Releases OTA 更新。支持 Kimi OAuth 与自定义 BYOK 提供商，需 Android 9+、4 GB 内存、800 MB 存储，无需 root。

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

- 零 PRoot/Termux 依赖，经内核 execve() 直接运行 bash/git/clang/rust/python/openjdk-21
- 内嵌 17 个原生 ARM64 MCP 插件市场，含 Ghidra 逆向、GitHub、Chromium DevTools 等工具集
- Android Keystore AES-256-GCM 硬件级凭据加密与会话令牌隔离
- 支持 EN/ZH/ES/AR 四语言（含全 RTL）与应用内 OTA 更新

## 适用场景

- 在无 root 的 Android 平板上运行本地编程代理工作台
- 通过 MCP 插件在手机上做二进制/APK/固件逆向分析
- 用 BYOK API key 接入自选模型提供商进行代理式编码

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L26: **Kimi Code for Android (`v2.9.0-r1`)** brings Moonshot AI's official open-source **Kimi Code (`@moonshot-ai/kap-se
> L54: Choose your language (**English**, **简体中文**, **Español**, or **العربية** with full RTL layout and bidirectional wri
> L103: |**Memory (RAM)**|`4 GB`|`8 GB – 16 GB` (especially when running Ghidra 12.1.4, Blender, or Chromium)|

## 星数曲线

```mermaid
xychart-beta
    title "Yhoanes/kimi-android 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-20", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-12 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `b89995ae3e53` · [字段定义](../../DATASET.md)*
