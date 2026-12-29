# 1Alcazer/dsh-android

⭐ 3 · Kotlin · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/1Alcazer/dsh-android) · [官网](https://github.com/1Alcazer/dsh-android/releases/latest) · 个人维护

**DeepSeek Harness 的原生 Android ARM64 封装（内置 Node.js）**

将 DeepSeek Harness（@deepseek-ai/dsh）打包为原生 Android ARM64 应用：内置 Bionic ELF 后端的 Node.js 26.14.0（libnode.so），通过本地回环 HTTP/WebSocket 服务器驱动 Chromium WebView 前端，无需模拟器或 proot。附带 pnpm、git、busybox、sqlite 等命令行工具，以及 GitHub、3D CAD、视频/图像、逆向工程四个内置插件套件。通过 Shizuku/ADB 桥实现非 root 的系统级控制（剪贴板、通知、TTS、文件）。安装方式为下载 APK 或从源码用 Python 脚本构建。默认权限模式为 danger-full-access。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Bionic 原生 Node.js 26.14.0 运行时，无需 proot/glibc 容器
- 四个内置插件套件：GitHub 工作流、OpenSCAD 3D 建模、ffmpeg 媒体处理、rizin 逆向分析
- Shizuku/ADB 桥提供剪贴板、通知、TTS 与文件意图的非 root 控制
- 提供 GitHub Releases 的 arm64 APK 下载与源码构建脚本

## 适用场景

- 在 Android 设备上直接运行 DeepSeek Harness 而不依赖模拟器
- 手机上进行参数化 3D 建模与网格转换
- 在移动端执行媒体剪辑、转码与图像编辑
- 对 APK/二进制文件做静态分析与反汇编

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L21: Full **DeepSeek Harness (`@deepseek-ai/dsh@0.3.0-rc.2` + Cordis `4.2.0`)** with a **native Android ARM64 (Bionic EL
> L26:  - `MainActivity` hosts Android's Chromium `WebView` against the local loopback HTTP/WebSocket server (`libnode.so`

## 星数曲线

```mermaid
xychart-beta
    title "1Alcazer/dsh-android 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `c724fcf35acf` · [字段定义](../../DATASET.md)*
