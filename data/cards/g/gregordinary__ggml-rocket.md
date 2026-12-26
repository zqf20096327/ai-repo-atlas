# gregordinary/ggml-rocket

⭐ 30 · C++ · MIT · 推送 2026-12-23 · [GitHub](https://github.com/gregordinary/ggml-rocket) · 个人维护

**为 Rockchip NPU 提供 ggml 后端，加速 llama.cpp/whisper.cpp 预填充**

一个运行时可加载的 ggml 后端（libggml-rocket.so），通过主线 rocket DRM 驱动把 LLM 与 Whisper 的 prefill 卸载到 RK3588 NPU，decode 留在 CPU。面向拥有 RK3588 开发板的用户，配合原版 llama.cpp、whisper.cpp 等 ggml 宿主使用，通过设置 GGML_BACKEND_PATH 环境变量即可把 NPU 作为 ggml 设备接入。需要与 rocket-userspace 驱动库并排源码编译构建，运行需 sudo 权限访问 /dev/accel 设备，并需 llama.cpp 的 --no-repack 等参数配合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 以运行时后端形式接入原版 llama.cpp 与 whisper.cpp，NPU 作为 ggml 设备出现
- 在 NPU 上运行 Whisper encoder 全程及多款模型的 prefill（Gemma、Qwen、Llama、Phi、Ministral 等）
- MoE 专家、FlashAttention、int8/int4/bf16 精度路由等可选卸载路径
- README 给出各模型 pp2048/pp512 吞吐与 CPU 对比及困惑度一致性数据

## 适用场景

- 在 RK3588 开发板上为 llama.cpp 推理加速 prefill 阶段
- 在 NPU 上端到端运行 Whisper encoder 做语音转录
- 在边缘设备上跑 MoE 模型的预填充

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: ggml-rocket is a drop-in ggml backend for Rockchip NPUs
> L16: It builds as a runtime-loadable `libggml-rocket.so` for stock llama.cpp, whisper.cpp and other

## 星数曲线

```mermaid
xychart-beta
    title "gregordinary/ggml-rocket 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-19", "2026-12-26"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-27 28 → 2026-12-26 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b75172d7db37` · [字段定义](../../DATASET.md)*
