# QuantFunc/ComfyUI-QuantFunc

⭐ 170 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/QuantFunc/ComfyUI-QuantFunc) · [官网](https://www.quantfunc.com/) · 组织维护 · 中文 README

**ComfyUI 的 C++/CUDA 扩散模型推理引擎，6GB 显卡可运行**

以 ComfyUI custom_nodes 形式安装的原生 C++/CUDA 扩散推理引擎，零 Python 模型依赖，覆盖 SM75/86/89/SM120 与 CUDA 12/13。提供 45 个模型（14 个扩散家族 + 7 类超分/4K 架构）的专属 Loader 节点、INT4 v3/INT8/A8W4/NVFP4 量化格式、FastVAE/FastCLIP 加速模块、多 GPU 配置与 49 个示例工作流。引擎从 Cloudflare R2 显式下载并经签名清单与 SHA-256 校验，启动时不联网。要求 NVIDIA GPU 6GB+ 显存，Linux/Windows。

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

- 原生 C++/CUDA 推理引擎，零 Python 模型依赖
- 支持 45 个模型、21 个家族，含 14 个扩散生成家族与 7 类超分/4K 架构
- INT4 v3 / INT8 / A8W4 / NVFP4 量化格式与 4-SM 统一 checkpoint
- FastVAE/FastCLIP 加速模块、多 GPU 配置与 49 个现成工作流

## 适用场景

- 低显存（6GB+）NVIDIA 显卡上运行大型扩散模型
- 为 ComfyUI 工作流加速图像/视频生成与超分任务
- 离线部署场景下使用签名校验的本地推理引擎
- 多 GPU 环境下并行运行视频生成与 4K 放大

## 场景标签

`图像生成` `视频生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L30: Native C++/CUDA diffusion inference engine for ComfyUI — **zero Python model dependencies**, full **SM75 / SM86 / S
> L76: - **AI Agent Skills (one-prompt install & safe update):** Point Claude Code / Codex / Cursor at `skills/quantfunc_i

## 星数曲线

```mermaid
xychart-beta
    title "QuantFunc/ComfyUI-QuantFunc 星数(近 9 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 166 --> 176
    line [172, 174, 175, 167, 169, 168, 169, 170, 170]
```

2026-12-07 172 → 2027-01-02 170（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `23aaa89a9967` · [字段定义](../../DATASET.md)*
