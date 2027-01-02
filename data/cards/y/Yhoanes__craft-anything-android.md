# Yhoanes/craft-anything-android

⭐ 7 · Java · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/Yhoanes/craft-anything-android) · [官网](https://yhoanes.github.io/craft-anything-android/) · 个人维护

**ARM64 Android 端逆向工程与自主构建工作室 APK**

将开源 Craft Anything v0.7.0 的逆向工程工作台与 Study→Build→Check→Refine 自主软件创建引擎移植到 Android ARM64，以 85.2 MB 纯 Rust（egui+wgpu）原生 APK 形式发布，不依赖 PRoot/Electron/Termux。内置 335+ 二进制分析、反汇编、反编译与构建工具，支持 ELF/PE/APK/WASM/Unity 等格式检查，可一键安装设备端 Ghidra 12.1.4（含 OpenJDK 21）、Godot 编辑器与 Rust/Clang 工具链。默认零登录免费模型路由，支持浏览器 OAuth 与 BYOK 接入多家模型服务，带 MCP 插件市场与签名 OTA 更新。要求 Android 9+、arm64-v8a、4GB 起内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 335+ 清洁室逆向与深度剖析工具，覆盖 ELF/PE/APK/WASM/Unity/Unreal 等格式
- 零登录免费模型层：8 个 0 成本工具调用模型自动故障切换
- 设备端 Ghidra 12.1.4 ARM64 + OpenJDK 21 一键安装器
- 纯 Rust 原生 GPU UI（egui+wgpu），18 种界面语言

## 适用场景

- 在 Android 平板上对 APK、固件、二进制做反汇编与反编译分析
- 通过观察行为重建网站、应用或游戏的清洁室开发
- 在手机上离线运行 Rust/Clang/Ghidra 工具链构建软件
- 安装 ARM64 MCP 插件扩展剪辑、办公、安全审计等能力

## 场景标签

`模型网关` `网络安全` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L25: **Craft Anything for Android (`v0.7.0-r7`)** brings the full open-source **Craft Anything `v0.7.0`** reverse-engine
> L44: |**Zero-Login Free Models + Automatic Failover**|Works **immediately on first launch** with zero account, zero API 
> L46: |**335+ Clean-Room &amp; Deep Dissection Tools**|Hardware-style **Clean room / Deep** seal in the top ribbon backed

## 星数曲线

```mermaid
xychart-beta
    title "Yhoanes/craft-anything-android 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 4, 6, 6]
```

2026-12-26 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `9628c11e45f8` · [字段定义](../../DATASET.md)*
