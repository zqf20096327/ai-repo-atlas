# V3sr/chonk.cpp

⭐ 403 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/V3sr/chonk.cpp) · [官网](https://huggingface.co/collections/V3sr/chonkcpp-verified-single-gpu-moe-packs-6b2c3c4862fe30a887bae8be) · 个人维护

**单 GPU 稀疏 MoE 推理引擎：本地运行 95B-754B 级 GGUF 模型**

面向单张 NVIDIA GPU 的稀疏 MoE 推理引擎，通过 RAM 或 NVMe 卸载在一张显卡上运行 95B 至 560B（最高至 754B）参数的 GGUF 模型，支持 CUDA 与 Vulkan 后端及投机解码（DFly/DSpark draft）。以 Windows/Linux 安装脚本分发二进制，提供 chonk run/model/connect 子命令、chonk doctor 环境检查、OpenAI 兼容 API（localhost:8080/v1），也可对 llama.cpp 指定基线打补丁源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 GPU 运行 95B-560B MoE 模型，支持 RAM/NVMe 卸载
- CUDA 与 Vulkan 双后端，支持投机解码（DFly2.1/DSpark draft）
- OpenAI 兼容 API 与 chonk connect 客户端接入
- 提供二进制安装脚本与 llama.cpp 补丁源码构建

## 适用场景

- 在单张消费级 GPU 上本地运行超大 MoE 模型
- 将本地模型接入 Claude Code / Cursor 等 AI 编码客户端
- 低显存机器借助 NVMe 卸载运行量化大模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Run 95B to 560B MoE models on one GPU with RAM or NVMe offload.
> L79: OpenAI-compatible API at `http://127.0.0.1:8080/v1`

## 星数曲线

```mermaid
xychart-beta
    title "V3sr/chonk.cpp 星数(近 7 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 362 --> 400
    line [365, 375, 382, 387, 392, 397, 397]
```

2026-12-26 365 → 2027-01-02 397（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `60f133863ab4` · [字段定义](../../DATASET.md)*
