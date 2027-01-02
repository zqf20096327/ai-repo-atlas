# ShinMegamiBoson/lookatmyquant

⭐ 1,664 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ShinMegamiBoson/lookatmyquant) · [官网](https://lookatmyquant.com) · 个人维护

**量化编译器与 Apple Silicon/CUDA 推理运行时，为低显存设备部署大模型**

LookAtMyQuant 是一个量化编译器和多平台运行时：以 KL 散度衡量压缩对输出的影响，为模型各部分选择编码使模型在尺寸预算内损失最小，并提供 Apple Silicon（MLX）、NVIDIA CUDA 与 iOS/macOS（Swift）运行时。发布 Gemma 4 26B-A4B、Mistral 5 Nano 95B、DeepSeek-V4.1-Flash 等多档量化构建，支持投机解码、专家流式加载、前缀缓存与 OpenAI 兼容 serve 端点；检查点发布在 Hugging Face，代码为 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 KL 散度驱动的量化编译器，含思维链校准加权与三阶段字节分配器
- Apple Silicon（torch-free MLX）与 NVIDIA CUDA（Turing/Ada/Hopper）运行时
- 低内存预设与 SSD 专家流式加载（--preset auto/24gb_mac 等）
- OpenAI 兼容 lamq serve 端点，支持工具调用、reasoning 分离与图像输入

## 适用场景

- 在 16 GB 内存的 Mac 上运行 26B MoE 模型
- 在单张 24 GB H100/5090 上全驻留运行 95B 量化模型
- 在 Apple Silicon 或 NVIDIA GPU 上本地部署量化 LLM 并做基准测试

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: LookAtMyQuant is a quantization compiler and multi-platform runtime for Apple Silicon (MLX), NVIDIA GPUs (CUDA), and
> L74: Install with `pip install lookatmyquant` on Apple Silicon or `pip install 'lookatmyquant[cuda]'` on NVIDIA (or `pip

## 星数曲线

```mermaid
xychart-beta
    title "ShinMegamiBoson/lookatmyquant 星数(近 25 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 695 --> 1716
    line [780, 803, 813, 837, 970, 1060, 1099, 1152, 1248, 1271, 1356, 1396, 1422, 1453, 1476, 1494, 1503, 1526, 1538, 1547, 1560, 1584, 1604, 1631, 1631]
```

2026-12-06 780 → 2027-01-02 1,631（+851）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e0a189937be6` · [字段定义](../../DATASET.md)*
