# Yhoanes/qwen-android

⭐ 5 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/Yhoanes/qwen-android) · [官网](https://yhoanes.github.io/qwen-android/) · 个人维护

**在 Android 原生运行 Qwen Code 编码 Agent 的独立 ARM64 APK**

将 QwenLM/qwen-code（v0.29.2）的 qwen serve 守护进程与 React Web Shell 移植为自包含 93 MB 原生 ARM64 Android APK，通过内核 execve() 与 Rust+Zstandard JNI 引导在设备上直接运行，无需 PRoot、Electron、Gradle 或 root。内置 Android Keystore AES-256-GCM 凭据密封、SAF 文件选择、OTA 更新、GitHub 同步的 ARM64 MCP 插件市场及阿拉伯语 RTL 支持。要求 Android 9+ 与 arm64-v8a 设备，最低 4 GB 内存。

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

- 零 PRoot/Electron/Gradle 的原生 ARM64 移植，Rust+Zstd 引导约 2 秒
- GitHub 实时同步的 ARM64 MCP 插件市场，热加载无需重启
- Android Keystore AES-256-GCM 硬件级凭据加密与 OTA 更新
- 完整阿拉伯语 + RTL/BiDi 界面支持

## 适用场景

- 在手机或平板上直接运行 Qwen Code 自主编码 Agent
- 在设备上安装和管理原生 ARM64 MCP 插件
- 无 root 环境下通过 ADB Bridge/Shizuku 操作设备

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L25: **Qwen Code for Android (`v0.29.2-r2`)** brings Alibaba / QwenLM's official open-source **Qwen Code (`qwen serve` +
> L43: |**Desktop-Identical Qwen Code Experience**|Runs the authentic `QwenLM/qwen-code` `v0.29.2` daemon (`qwen serve --r
> L53: Run native compiled Rust MCP servers directly on-device inside Qwen Code with interactive `Classifier Approval` pro

## 星数曲线

```mermaid
xychart-beta
    title "Yhoanes/qwen-android 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-20", "2026-12-26"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-12 4 → 2026-12-26 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `71b550355e1e` · [字段定义](../../DATASET.md)*
