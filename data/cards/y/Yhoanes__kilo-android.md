# Yhoanes/kilo-android

⭐ 5 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/Yhoanes/kilo-android) · [官网](https://yhoanes.github.io/kilo-android/) · 个人维护

**将 Kilo Desktop agentic IDE 完整移植到 ARM64 Android 的独立 APK**

Kilo for Android 是 Kilo Desktop agentic IDE 工作台在 arm64-v8a Android 上的独立移植版，内置官方 @kilocode/cli-linux-arm64 v7.8.40 agent 引擎，不经 PRoot/QEMU/Termux，通过 Rust+Zstd 引导在应用沙箱内直接于内核 execve() 运行 glibc+Node.js 运行时与 kilo.elf。包含 13 个桌面插件、Ghostty WASM PTY 终端、Git diff 引擎、本地 GGUF 推理路由与 MCP 插件宿主，支持 17 个 ARM64 MCP 插件市场与 RSA-4096 OTA 更新。要求 Android 9.0+、arm64 CPU、4GB 内存起。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零 PRoot/Termux 依赖，直接在 Android 内核 execve() 运行完整 Kilo Desktop 内核与 CLI agent 引擎
- 本地 GGUF 模型推理路由（kilo.local-inference），支持设备端私有模型
- 17 个原生 ARM64 Rust MCP 插件市场，与 327 个官方条目并列
- RSA-4096 签名校验的 GitHub Releases OTA 与 16 KB 页对齐引导

## 适用场景

- 在 Android 平板/手机上运行 Kilo agentic IDE 进行多窗格 agent 编码工作
- 设备端离线运行本地 GGUF 模型驱动 agent
- 在移动设备上进行二进制/固件逆向等插件化工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L27: **Kilo for Android** is a standalone, native `arm64-v8a` Android port of the complete **Kilo Desktop** agentic IDE 
> L62: Open **Agent**, **Ghostty WASM Terminal**, **Browser**, and **Files** side-by-side in Split Tiles or touch-swipeabl
> L43: |**Zero-Electron Desktop Kernel**|Custom `android-kernel.mjs` and `kilo-serve.mjs` run all 13 official Kilo Desktop

## 星数曲线

```mermaid
xychart-beta
    title "Yhoanes/kilo-android 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-20", "2026-12-25"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-12 4 → 2026-12-25 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `be48efb0a07d` · [字段定义](../../DATASET.md)*
