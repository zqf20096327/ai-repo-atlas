# HoboStank/icecore

⭐ 17 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/HoboStank/icecore) · 个人维护

**在本地 PC 上可视化运行中的 LLM 内部结构的教学工具**

icecore 在用户自己的 PC 上加载 GGUF 模型文件（llama.cpp/Ollama/LM Studio 所用格式），以"十二层楼"的形式逐层展示模型内部：每层的真实数值、单个神经元的权重、一个词在模型中的传播路径、字节级存储解码、LoRA 适配器对比等。通过启动脚本安装，首_run 下载 uv、helper 与官方 llama.cpp 构建（CUDA/Vulkan/CPU 自适应并回退），仅监听 127.0.0.1，不发送任何数据。提供 Windows 与 Linux 版本，Mac 后续支持；目前仅在少数 PC 上完成测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 从模型文件读取真实数值展示每层与单个神经元的权重，缺失数据显示为不可用而非猜测
- 内置 llama.cpp 运行时，支持 CUDA/Vulkan/CPU 后端自动选择与回退
- Live 模式实时展示 MoE 路由器每词选择的专家
- 模型超出显存时可自动分摊到内存，并提供禁用内存映射的开关

## 适用场景

- 在本地学习 LLM 推理的逐层过程与数值表示
- 检查自己 GGUF 模型文件的内部结构与量化细节
- 对比微调后的模型与原始模型的差异
- 在本地运行模型并观察 MoE 专家路由的实际选择

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: icecore: see inside any AI model while it runs, and fit it to your GPU
> L7: See inside an AI model file on your own PC: every layer, every table, down to one neuron's weights. Follow one word
> L133: |Explore|the whole model, then a layer, a part, an expert, and one neuron's real weights; with Live on, the parts 

## 星数曲线

```mermaid
xychart-beta
    title "HoboStank/icecore 星数(近 8 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-22", "2027-01-01"]
    y-axis "stars" 2 --> 18
    line [3, 8, 10, 13, 15, 16, 17, 17]
```

2026-12-09 3 → 2027-01-01 17（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d1cb84e9bdf3` · [字段定义](../../DATASET.md)*
