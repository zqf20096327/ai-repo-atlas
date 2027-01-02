# IHaBiS02/ComfyUI-MAGI2-FITQ

⭐ 6 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/IHaBiS02/ComfyUI-MAGI2-FITQ) · 个人维护

**ComfyUI 节点：低显存本地量化运行 MAGI-2 生成音视频**

为 Sand.ai MAGI-2（482B/114B）与 Qwen3.5-27B 文本编码器提供 ComfyUI 自定义节点、推理运行时与离线 FITQ 2.0 量化器：通过 NVMe 流式读取、层级 offload、分组 MoE 解码与多 GPU 头并行，在 4 GB VRAM + 32 GB RAM + NVMe SSD 上加载 482B 模型，也提供多 GPU 分发模式；内置 TurboVAED 解码器、DMD2 6-step LoRA 运行时挂载与量化 CLI 脚本。依赖 ComfyUI-FITQ 共同安装，面向使用 ComfyUI 的本地视频生成用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 482B MAGI-2 在 4 GB VRAM + 32 GB RAM + NVMe SSD 上推理（NVMe 流式 + 核心 offload）
- 单进程多 GPU：16 个 MoE 路由头分发到任意数量 GPU（含异构显存组合）
- 内置纯 PyTorch TurboVAED 解码器与自动空间分块平铺
- 离线 GPTAQ/LDLQ 量化 CLI，支持目标 bpw 与字节上限求解器

## 适用场景

- 在低显存消费级 GPU 上本地运行 MAGI-2 生成视频与音频
- 对 MAGI-2/Qwen3.5 原始权重做自定义混合精度量化
- 多 GPU 环境下并行分配 MoE 路由头推理

## 场景标签

`视频生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L3: Standalone ComfyUI custom nodes, high-performance inference runtime (4 GB VRAM to multi-GPU), and offline **FITQ 2.0
> L16: - **482B MAGI-2 on 4 GB VRAM + 32 GB RAM + NVMe SSD**:
> L46: |`MAGI2ModelLoader`|`MAGI-2 FITQ2 Model Loader (Resident / NVMe)`|Load sharded directory or unified `.safetensors` 

## 星数曲线

```mermaid
xychart-beta
    title "IHaBiS02/ComfyUI-MAGI2-FITQ 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 7
    line [4, 6, 6]
```

2026-12-31 4 → 2027-01-02 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `05673396e753` · [字段定义](../../DATASET.md)*
