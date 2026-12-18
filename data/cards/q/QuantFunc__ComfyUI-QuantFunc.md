# QuantFunc/ComfyUI-QuantFunc

⭐ 168 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/QuantFunc/ComfyUI-QuantFunc) · [官网](https://www.quantfunc.com/) · 组织维护 · 中文 README

**ComfyUI 的 C++/CUDA 扩散模型推理加速引擎插件**

以 ComfyUI custom_nodes 形式安装的原生 C++/CUDA 推理引擎，覆盖 SM75/SM86/SM89/SM120 四代 GPU（Linux/Windows，CUDA 12/13），支持 18 个模型家族 40 个模型（13 个扩散家族 + 5 个 VSR/4K 架构），提供 INT4 v3 与 INT8/A8W4/NVFP4 量化格式、FastVAE/FastCLIP 加速模块、多 GPU 配置和 42 个示例工作流。引擎二进制经签名 manifest 与 SHA-256 校验后从 R2 显式下载，启动不联网。Pro 4-bit 与 Multi-GPU 提供 7 天免密钥试用。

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

- 原生 C++/CUDA 推理，零 Python 模型依赖
- INT4 v3 统一 4-SM checkpoint，兼容 SM75–SM120
- 40 模型/18 家族的专用 Loader 节点与 42 个示例工作流
- FastVAE 13/13、FastCLIP 12 个（7 种原生架构）加速模块

## 适用场景

- 在 6 GB 显存 GPU 上运行大型扩散模型生成图像/视频
- 为 ComfyUI 工作流加速视频超分与 4K 上采样
- 离线环境部署签名校验的推理引擎
- 多 GPU 分摊扩散推理负载

## 场景标签

`图像生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L30: Native C++/CUDA diffusion inference engine for ComfyUI — **zero Python model dependencies**, full **SM75 / SM86 / S
> L46: ## Install & Update
> L77: - **Requirements & Full Guides:** NVIDIA GPU with **6 GB+ VRAM** (SM75 / SM86 / SM89 / SM120), Linux or Windows, CU

## 星数曲线

```mermaid
xychart-beta
    title "QuantFunc/ComfyUI-QuantFunc 星数(近 6 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 166 --> 176
    line [172, 174, 175, 167, 169, 168]
```

2026-12-07 172 → 2026-12-18 168（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4820fff4117b` · [字段定义](../../DATASET.md)*
