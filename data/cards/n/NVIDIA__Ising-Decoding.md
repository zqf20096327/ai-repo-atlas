# NVIDIA/Ising-Decoding

⭐ 125 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/NVIDIA/Ising-Decoding) · [官网](https://developer.nvidia.com/ising) · 组织维护

**为量子纠错解码器提供 AI 训练配方与预训练模型**

NVIDIA 发布的量子纠错（QEC）解码器训练配方库：神经网络读取跨空间与时间的探测器征兆，预测修正以降低征兆密度，再由全局解码器（表面码用 PyMatching、色码用 Chromobius）给出最终逻辑判定。支持 surface 与 color 两个码族，共用一份公开配置与一个运行脚本；预训练模型以 SafeTensors 发布在 Hugging Face（需 token 访问）。依赖 Python 3.11+ 与 PyTorch/CUDA 栈，提供训练与推理两条路径，附带 NCCL/Windows 等故障排查指引。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 表面码与色码共用单一公开配置（conf/config_public.yaml）与运行脚本
- 预训练解码模型发布于 Hugging Face，含 Fast/Accurate/Experimental-Ultra 档位
- 色码运行于 Torch + cuStabilizer 运行时，训练需 cuquantum-python CUDA 构建
- 支持将 .pt 检查点导出为 SafeTensors

## 适用场景

- 为表面码/色码量子纠错实验部署预训练预解码器
- 在自定义噪声模型下训练自己的 QEC 解码模型
- 对解码管线做逻辑错误率评估

## 场景标签

`模型训练` `模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L14: This repo offers AI training recipes to build, customize and deploy scalable quantum error correction **decoders**:
> L17: - It predicts corrections that reduce syndrome density / improve decoding
> L22: - **Surface code** — the primary path, with pre-trained models published on Hugging Face. PyMatching is the global 

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/Ising-Decoding 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-12-02", "2026-12-10", "2026-12-15", "2026-12-19"]
    y-axis "stars" 121 --> 127
    line [122, 124, 125, 126, 125, 125]
```

2026-11-20 122 → 2026-12-19 125（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `fdbff2342007` · [字段定义](../../DATASET.md)*
