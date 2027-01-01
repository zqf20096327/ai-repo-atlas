# hackoilll000/OPENOFF_AI

⭐ 7 · Kotlin · MIT · 推送 2026-12-23 · [GitHub](https://github.com/hackoilll000/OPENOFF_AI) · 个人维护

**Android 离线运行本地量化 LLM 的隐私应用**

LocalVault（OPENOFF AI）是离线优先的 Android 应用，直接在设备端运行量化 GGUF/ONNX/TensorFlow Lite 模型，捆绑 llama.cpp、ONNX Runtime 与 TFLite 三种运行时并统一路由到 Chat/Studio/Hub/Vault/Monitor 标签页。提供 Hugging Face 模型浏览器（可断点续传下载）、SAF 本地模型导入、AES-256-GCM 加密存储、顶栏 Offline/Vault Lock 硬阻断出站网络，以及 RAM/热状态探测的硬件护栏。APK 仅 arm64-v8a，签名仍为 debugConfig，未托管于 GitHub Releases，F-Droid/IzzyOnDroid 上架尚有阻塞项，LICENSE 与 NOTICE 存在许可表述冲突。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 捆绑 llama.cpp (0.5.3)、ONNX Runtime (1.21.0)、TFLite (2.16.1) 多运行时统一路由
- Offline/Vault Lock 硬阻断应用内所有出站 OkHttp 请求
- Hugging Face 模型浏览器支持断点续传、并行分段下载与 SHA-256 校验
- 硬件感知护栏：探测 RAM/CPU/SIMD/热状态并施加 n_ctx 上限

## 适用场景

- 无网络环境下在 Android 手机上运行本地 LLM 对话
- 通过 SAF 导入自有 .gguf/.onnx/.tflite 模型文件离线使用
- 对遥测敏感的用户希望零分析 SDK 的设备端推理

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L26: **LocalVault** (`OPENOFF AI — LocalVault Edition`, package ID `com.aistudio.localvault.qzrmxk`) is an offline-first
> L28: Once you download or import a compatible model file, **inference runs entirely on your phone with zero cloud accoun
> L63: - **Multi-Runtime Architecture:** Bundles `llama.cpp` (`0.5.3`), **ONNX Runtime** (`1.21.0`), and **TensorFlow Lite

## 星数曲线

```mermaid
xychart-beta
    title "hackoilll000/OPENOFF_AI 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 8
    line [4, 6, 7, 7]
```

2026-12-24 4 → 2027-01-01 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `247e588a12d7` · [字段定义](../../DATASET.md)*
