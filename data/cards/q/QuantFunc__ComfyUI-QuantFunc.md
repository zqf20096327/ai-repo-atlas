# QuantFunc/ComfyUI-QuantFunc

⭐ 168 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/QuantFunc/ComfyUI-QuantFunc) · [官网](https://www.quantfunc.com/) · 组织维护 · 中文 README

**给 ComfyUI 的 C++/CUDA 量化扩散推理引擎插件**

以 ComfyUI custom_node 形式安装的 C++/CUDA 扩散推理引擎，覆盖 SM75/86/89/SM120 四代 GPU（Linux/Windows，CUDA 12/13），支持 18 个模型家族 40 个模型（13 个扩散家族 + 5 个视频超分/4K 架构），提供 INT4/INT8/A8W4/NVFP4 量化、FastVAE/FastCLIP 加速模块、多 GPU 配置与 44 个示例工作流。引擎二进制通过签名的 R2 清单显式下载并做 SHA-256 校验，启动时不联网。Pro 4-bit 与 Multi-GPU 提供 7 天免密钥试用。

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

- 原生 C++/CUDA 引擎，无 Python 模型依赖，支持 SM75–SM120 与 CUDA 12/13
- 18 个模型家族 40 个模型的专用 Loader 节点（FLUX、MiniMax-H3、LTX-2.5、Qwen-Image、Wan 2.2 等）
- FastVAE/FastCLIP 加速模块与多 GPU（ulysses_sp/cfg_parallel/stage_split）支持
- 离线优先：启动 0 次网络调用，引擎经签名清单 + SHA-256 校验

## 适用场景

- 在 6 GB 显存级消费级 GPU 上运行大型扩散模型
- 在 ComfyUI 中加速图像/视频生成与 4K 超分工作流
- 多 GPU 环境下拆分扩散推理负载
- 离线环境部署带签名校验的推理引擎

## 场景标签

`图像生成` `视频生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L30: Native C++/CUDA diffusion inference engine for ComfyUI — **zero Python model dependencies**, full **SM75 / SM86 / S
> L83: All **13 diffusion families** ship with dedicated native loaders (`QuantFunc*Loader`), automatic safetensors verifi

## 星数曲线

```mermaid
xychart-beta
    title "QuantFunc/ComfyUI-QuantFunc 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-24"]
    y-axis "stars" 166 --> 176
    line [172, 174, 175, 167, 169, 168, 168]
```

2026-12-07 172 → 2026-12-24 168（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b4aa87bfa819` · [字段定义](../../DATASET.md)*
