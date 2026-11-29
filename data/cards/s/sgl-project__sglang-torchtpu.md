# sgl-project/sglang-torchtpu

⭐ 90 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/sgl-project/sglang-torchtpu) · 组织维护

**在 Google TPU 上运行 SGLang 推理服务的后端插件**

SGLang 的 TPU 插件，通过 torch_tpu 与 Pallas 内核将 SGLang 推理引擎带到 Google TPU（TPU7x Ironwood）。提供 OpenAI 兼容 API、前缀缓存、KV 卸载、PD 分离与编码器分离等 serving 能力，支持张量/专家/数据/流水线/上下文并行，以及 EAGLE3、MTP 等投机解码。安装方式包括 Docker 镜像、release wheel 或源码；单机单元测试可无 TPU 运行，端到端测试需 TPU 硬件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PyTorch 原生开发流程 + torch.compile 部署到 TPU7x
- 支持 PD 分离、编码器分离（EPD）、TP 重分片等多种拓扑
- 投机解码：EAGLE3、DFlash、DFlash2、DSPark、MTP
- 低精度推理：FP8、MXFP4、INT4 W4A16、FP8 KV cache

## 适用场景

- 在 Google TPU 上部署大模型与视觉语言模型服务
- 用 OpenAI 兼容客户端接入 SGLang 推理接口
- 对 TPU 上的模型服务做 benchmark 与精度测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: SGLang-TorchTPU brings SGLang to Google TPUs through **torch_tpu** and **Pallas kernels**. Serve large language and
> L130: SGLang-TorchTPU is the PyTorch-native TPU backend in the SGLang ecosystem, alongside the JAX-based SGL-JAX. It bri

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sglang-torchtpu 星数(近 19 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 64 --> 92
    line [67, 68, 70, 71, 73, 66, 75, 76, 78, 81, 82, 84, 85, 86, 87, 88, 89, 90, 90]
```

2026-10-27 67 → 2026-11-29 90（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `3293e83051e2` · [字段定义](../../DATASET.md)*
