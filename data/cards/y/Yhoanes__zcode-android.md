# Yhoanes/zcode-android

⭐ 7 · Python · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/Yhoanes/zcode-android) · [官网](https://yhoanes.github.io/zcode-android/) · 个人维护

**在 Android 手机本地原生运行 ZCode 自主编程 agent 的 IDE**

将 zai-org/ZCode v4.0.0 自主编程 agent 工作区（@zcode/web + server + cli）打包为 84 MB 原生 ARM64 Android APK：通过内核 execve() 直接在移动硅片上执行，内嵌 Node.js v24 ARM64 运行时与 Rust+Zstandard 引导引擎，配 Android Keystore AES-256-GCM 凭据保管与 10 字节前缀对齐的 Bionic 用户空间（bash/git/clang/rust/python/openjdk-21 等）。无需 PRoot、Electron、Gradle 或 Root。提供 GitHub 同步的 ARM64 插件市场（17 个 MCP 插件）与应用内 OTA 更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零 PRoot/Electron/Gradle，经内核 execve() 直接本地执行 ARM64 二进制
- 硬件级 Android Keystore AES-256-GCM 凭据加密保管
- GitHub 实时同步的 ARM64 MCP 插件市场（17 插件，含 Ghidra/Blender/GitHub MCP 等）
- 支持 GLM-5.4/GLM-5.3-Flash 及 BYOK 自定义 Provider（OpenAI/Anthropic 兼容）

## 适用场景

- 在手机或平板上本地运行自主编程 agent 完成编码任务
- 在移动设备上管理 MCP 插件、技能与子代理
- 无需电脑即可构建 Android APK 或进行逆向分析

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L24: **ZCode for Android (`v4.0.0-r2`)** brings the full open-source **ZCode (`@zcode/server` + `@zcode/web` + `@zcode/c
> L42: |**Desktop-Identical ZCode Experience**|Runs the authentic `@zcode/web` React 19 UI, `@zcode/server` (`Hono` + `@ho

## 星数曲线

```mermaid
xychart-beta
    title "Yhoanes/zcode-android 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-20", "2026-12-23"]
    y-axis "stars" 2 --> 8
    line [3, 4, 6, 7, 7]
```

2026-12-04 3 → 2026-12-23 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `11876423b8e1` · [字段定义](../../DATASET.md)*
