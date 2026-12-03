# pytestchunk/rvc-v2-realtime-ai-voice-changer-local-x64

⭐ 166 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/pytestchunk/rvc-v2-realtime-ai-voice-changer-local-x64) · 个人维护

**Windows 免编译的 RVC v2 实时 AI 变声便携包**

预配置的自包含 Windows x64 发行包，内置 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，宣称无需全局 Python 环境或手动 C++ 编译即可启动。提供一键本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型/LoRA/工作流以单一便携目录组织。要求 NVIDIA RTX GPU（低显存通过量化适配），最低 4GB 内存，依赖 Visual C++ Redistributable（已捆绑）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预捆绑 CUDA 12.8 与 Triton 的免编译运行环境
- GGUF/FP8 量化支持 8–24GB VRAM 的 NVIDIA RTX GPU
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 模型、LoRA、工作流 JSON 集中于便携目录

## 适用场景

- 在本地 GPU 上低延迟实时变声
- 不想配置 Python/C++ 环境直接运行变声工具
- 为变声流程调用 OpenAI 兼容 API 接口

## 场景标签

 · 领域:音频/语音处理工具

## 证据(README 行号)

> L13: **RVC v2 Realtime AI Voice Changer CUDA** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution
> L18: - **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "pytestchunk/rvc-v2-realtime-ai-voice-changer-local-x64 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 165 --> 172
    line [171, 166]
```

2026-12-02 171 → 2026-12-03 166（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `c0d3712b8e00` · [字段定义](../../DATASET.md)*
