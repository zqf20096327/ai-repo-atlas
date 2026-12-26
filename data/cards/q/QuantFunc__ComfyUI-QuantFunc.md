# QuantFunc/ComfyUI-QuantFunc

⭐ 168 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/QuantFunc/ComfyUI-QuantFunc) · [官网](https://www.quantfunc.com/) · 组织维护 · 中文 README

**ComfyUI 的 C++/CUDA 扩散模型量化推理引擎插件**

以 ComfyUI 自定义节点形式发布的原生 C++/CUDA 推理引擎，提供 INT4/INT8/A8W4/NVFP4 量化检查点加载、FastVAE/FastCLIP 加速模块、多 GPU 配置与 44 个示例工作流，覆盖 18 个模型家族（13 个扩散家族与 5 个视频超分/4K 架构）。安装需克隆到 custom_nodes 并运行 update.py 下载签名引擎；要求 NVIDIA GPU 6 GB+ VRAM、SM75–SM120、CUDA 12/13，Linux 或 Windows。Pro 4-bit 与 Multi-GPU 提供 7 天免密钥试用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 C++/CUDA 引擎，零 Python 模型依赖，支持 INT4 v3/INT8/A8W4/NVFP4 格式
- 覆盖 18 个模型家族 40 个模型，含 13/13 FastVAE 与 12 个 FastCLIP 文本编码器架构
- 多 GPU 配置（ulysses_sp/cfg_parallel/stage_split）与 6 GB+ 流式零 OOM
- 离线优先：0 启动网络调用，签名清单 + SHA-256 校验交付

## 适用场景

- 在 6 GB 显存显卡上运行 MiniMax-H3 等大型扩散模型
- 为 ComfyUI 图像/视频生成工作流加速并降低显存占用
- 用 SeedVR2/FlashVSR 等节点做视频超分与 4K 放大
- 多 GPU 环境下并行运行扩散模型推理

## 场景标签

`图像生成` `视频生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L30: Native C++/CUDA diffusion inference engine for ComfyUI — **zero Python model dependencies**, full **SM75 / SM86 / S
> L46: ## Install & Update
> L77: - **Requirements & Full Guides:** NVIDIA GPU with **6 GB+ VRAM** (SM75 / SM86 / SM89 / SM120), Linux or Windows, CU

## 星数曲线

```mermaid
xychart-beta
    title "QuantFunc/ComfyUI-QuantFunc 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-26"]
    y-axis "stars" 166 --> 176
    line [172, 174, 175, 167, 169, 168, 168]
```

2026-12-07 172 → 2026-12-26 168（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5c0327797b25` · [字段定义](../../DATASET.md)*
