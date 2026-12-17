# QuantFunc/ComfyUI-QuantFunc

⭐ 169 · Python · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/QuantFunc/ComfyUI-QuantFunc) · [官网](https://www.quantfunc.com/) · 组织维护 · 中文 README

**为 ComfyUI 提供量化加速的扩散模型推理引擎插件**

以 C++/CUDA 实现的 ComfyUI 自定义节点插件，为 MiniMax-H3、LTX-2.5、Krea-2、Qwen-Image-2.1 四个扩散模型家族提供量化推理：支持自研 INT4 及官方 INT8 ConvRot、A8W4、NVFP4 检查点，格式由 .safetensors 元数据自动检测。通过 pinned_memory 异步块流式降低显存占用（README 称 6 GB+ GPU 可运行），支持 LoRA、缓存与权重就地复用；官方格式检查点离线运行无需 API key。安装方式为克隆到 ComfyUI/custom_nodes 后重启，插件按 OS/CUDA/GPU 自动装载原生引擎。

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

- 支持 QuantFunc INT4 与官方 INT8 ConvRot / A8W4 / NVFP4 检查点，零转换加载
- pinned_memory 流式加载，README 称 33B MiniMax-H3 可 100% GPU 驻留于 13.8–14.6 GiB
- 格式由 .safetensors 元数据自动检测，提供 Drop-in ComfyUI 节点接入原生文本编码器/VAE/采样器
- 覆盖 Turing SM75 至 Blackwell SM120 四代 GPU 架构，离线运行零遥测

## 适用场景

- 在显存有限的 GPU 上运行大参数量扩散模型
- 为 ComfyUI 图像/视频生成工作流替换量化加载节点
- 在无网络环境下使用官方量化检查点离线生成

## 场景标签

`图像生成` `视频生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L21: # ComfyUI-QuantFunc
> L25: Native C++/CUDA ComfyUI plugin for **QuantFunc** — **the fastest diffusion model inference engine** for **MiniMax-H
> L29: - **Drop-in ComfyUI nodes:** Native loaders for all 4 families (incl. LTX-2.5 quantized connectors & `QuantFuncVide

## 星数曲线

```mermaid
xychart-beta
    title "QuantFunc/ComfyUI-QuantFunc 星数(近 5 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 166 --> 176
    line [172, 174, 175, 167, 169]
```

2026-12-07 172 → 2026-12-17 169（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c8b1aeed64ea` · [字段定义](../../DATASET.md)*
