# ExperimentalMachines/openweights

⭐ 14 · Kotlin · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/ExperimentalMachines/openweights) · [官网](https://play.google.com/store/apps/details?id=io.github.alpharomercoma.openweights) · 组织维护

**Android 手机上本地运行 Hugging Face 开源权重模型的客户端**

Android 应用，用于在设备上本地运行开源权重语言模型：内置 Hugging Face 搜索（覆盖 GGUF 与 ExecuTorch 格式），在下载前通过远程读取 GGUF 头判断模型是否适配手机内存；同一安装包内置 llama.cpp 与 ExecuTorch 两个推理运行时。聊天支持分支、上下文折叠与 token 统计，附带 17 个工具的受限 Agent（联网搜索、共享文件夹文件操作、沙箱 JS、跨会话记忆、任务计划）。无账号、无遥测，Hugging Face token 存于硬件 Keystore。需 Android 12+ 的 64 位 Arm 手机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双运行时（llama.cpp 跑 GGUF、ExecuTorch 跑 .pte）打包在同一 28.8 MB 安装包
- 下载前经 HTTP range 请求读取 GGUF 头，给出内存适配判定
- 17 个工具的 Agent，提供 /ask、/auto、/plan、/yolo 四种运行模式
- 无账号、无分析、无崩溃上报；下载可断点续传并经 SHA-256 校验

## 适用场景

- 在 Android 手机上离线运行开源大模型聊天
- 下载模型前评估设备内存能否运行该模型
- 在设备端运行带联网搜索与文件操作的受限 Agent

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L12: OpenWeights is an Android app for running open-weight language models locally. Search
> L34: **Two runtimes, one build.** llama.cpp runs GGUF files;
> L163: - Android 12 (API 31) or newer, on a 64-bit Arm phone (`arm64-v8a`).

## 星数曲线

```mermaid
xychart-beta
    title "ExperimentalMachines/openweights 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10", "2026-12-20", "2026-12-21", "2026-12-25"]
    y-axis "stars" 9 --> 15
    line [10, 11, 12, 13, 14, 14]
```

2026-12-04 10 → 2026-12-25 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `141e427ca8a1` · [字段定义](../../DATASET.md)*
