# QuantFunc/ComfyUI-QuantFunc

⭐ 168 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/QuantFunc/ComfyUI-QuantFunc) · [官网](https://www.quantfunc.com/) · 组织维护 · 中文 README

**ComfyUI 的 C++/CUDA 量化扩散推理引擎插件**

面向 ComfyUI 的原生 C++/CUDA 扩散模型推理引擎，以替换 loader 节点的插件形式接入，覆盖 13 个模型家族并附带 38 个工作流；支持 QuantFunc INT4 及官方 INT8/A8W4/NVFP4 权重直接加载，内置 QuantFuncFastVAE 加速 12 类 VAE 并带 PyTorch 回退。README 声称最低 6 GB+ 显存可运行、零 Python 模型依赖、启动时零后台网络调用与遥测。安装方式包括源码与二进制包，需 CUDA 12/13 与 SM75-SM120 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 C++/CUDA 推理引擎，零 Python 模型依赖
- 覆盖 13 个模型家族，1 个 loader 节点替换即接入
- 支持 QuantFunc INT4 与官方 INT8/A8W4/NVFP4 权重直接运行
- QuantFuncFastVAE 单下拉框加速 12/13 家族 VAE，带透明 PyTorch 回退

## 适用场景

- 低显存 GPU（6 GB+）上运行大型视频/图像扩散模型
- 为 ComfyUI 现有工作流加速生成推理
- 离线环境下加载官方量化权重进行图像/视频生成

## 场景标签

`图像生成` `视频生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L25: # ComfyUI-QuantFunc
> L29: Native C++/CUDA diffusion inference engine for ComfyUI — **zero Python model dependencies**, full **SM75 / SM86 / S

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e04310dea8be` · [字段定义](../../DATASET.md)*
