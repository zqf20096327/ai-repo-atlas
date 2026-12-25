# fyzsd/LocalMind

⭐ 10 · Kotlin · MIT · 推送 2026-12-20 · [GitHub](https://github.com/fyzsd/LocalMind) · 个人维护 · 中文 README

**Android 本地大模型客户端：离线 GGUF 推理，也可转在线接口**

在 Android 手机上本地运行大模型的客户端，推理引擎 llama.cpp 经 NDK+JNI 编译进 APK，默认完全离线，不 Root、不要存储权限。提供本地 GGUF 目录扫描与加载、内置 Qwen3 模型库（带内存需求标注、测速选源、镜像切换）、CoT 思考过程开关、流式输出（显示 token 数与 tok/s）、可编辑系统预设与生成参数。需联网时可把请求转到任意 OpenAI 兼容接口，预设 DeepSeek/OpenAI/Kimi/硅基流动。限制：纯 CPU 推理、仅 arm64-v8a、每轮重建 KV cache。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- llama.cpp 编译进 APK，GGUF 模型本机离线推理
- 本地模型目录自动扫描 .gguf，SAF fd 零拷贝 mmap 加载
- 内置 Qwen3 0.6B–8B 模型库，测速选源并自动切镜像
- CoT 思考过程可开关，回复标注模型与在线/本地来源

## 适用场景

- 断网环境下在手机上与本地模型对话
- 集中管理 Download 目录下的 GGUF 模型文件并一键加载
- 需要隐私场景下不经过云端的推理
- 填一个 OpenAI 兼容接口的 key 作为离线之外的备选通道

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: 在手机上**本地运行大模型**的 Android 客户端。推理引擎是 llama.cpp（NDK + JNI 编译进 APK），
> L17: - **离线优先**：GGUF 模型直接在本机推理，断网可用
> L20: - **可选在线**：预设 DeepSeek / OpenAI / Kimi / 硅基流动，只填 key 就能用；`online.presets` 可自己增删

## 星数曲线

```mermaid
xychart-beta
    title "fyzsd/LocalMind 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-17", "2026-12-21", "2026-12-25"]
    y-axis "stars" 6 --> 11
    line [7, 8, 9, 10, 10]
```

2026-12-10 7 → 2026-12-25 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `92b03ba2719b` · [字段定义](../../DATASET.md)*
