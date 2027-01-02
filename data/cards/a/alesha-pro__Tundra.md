# alesha-pro/Tundra

⭐ 471 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/alesha-pro/Tundra) · 个人维护

**面向 Ampere GPU 的本地 LLM 推理引擎与 API 服务**

针对 NVIDIA Ampere（sm_86/sm_80）架构的 LLM 推理引擎，读取 GGUF 等格式权重，将 MoE 专家保留在显存或按需从 RAM/NVMe 流式加载，支持单卡与多卡张量并行。启动后提供 WebUI 及 OpenAI、Anthropic 兼容 API，支持工具调用、prompt 缓存、vision 与 LoRA 适配器加载。通过发布归档安装，另提供多种模型的 prepare/serve 配置命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 OpenAI 与 Anthropic 兼容 API（端口 8080/v1）及 WebUI
- 支持专家权重 RAM/NVMe offload 与多卡张量并行（--tp）
- 支持 --cvec 控制向量 steering 与 LoRA 适配器加载
- 图像编码器可运行在 CPU 上

## 适用场景

- 在单张 RTX 3090 上本地运行 35B 级 MoE 模型
- 为本地应用提供 OpenAI 兼容的推理服务端点
- 在显存不足时用 RAM/NVMe 分摊专家权重

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  Ampere-first LLM inference engine.
> L18: - **Serve your apps.** Use the WebUI or OpenAI and Anthropic APIs with tools, thinking, prompt caching and vision o

## 星数曲线

```mermaid
xychart-beta
    title "alesha-pro/Tundra 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 38 --> 510
    line [77, 380, 448, 471, 471]
```

2026-12-28 77 → 2027-01-02 471（+394）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `a1654b023ca0` · [字段定义](../../DATASET.md)*
