# fgroo/NoTensorStrata

⭐ 31 · C++ · MIT · 推送 2026-12-25 · [GitHub](https://github.com/fgroo/NoTensorStrata) · 个人维护

**面向 AMD RDNA2 消费级显卡的本地 LLM 推理运行时**

Strata 的一个 fork，为消费级 AMD RDNA2（gfx1030 等）显卡调优的 LLM 推理引擎：内置 RDNA2 内核、NVFP4 KV cache、RAM KV streaming、DFlash2 推测解码与 256K 默认上下文，默认开启视频/图像输入。通过 CLI 完成交互式模型下载（Hugging Face 固定提交、SHA-256 校验）与配置，以 OpenAI 兼容 API 在本地端口提供服务；自带基准门禁协议与自适应调参工具。支持三款模型，其余需克隆上游。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RDNA2 内核（EXPDEC expert kernels、Wave32 DFlash2 Q4 GEMM）
- NVFP4 KV cache 与 RAM KV streaming 降低显存占用
- DFlash2 无损推测解码，q40 默认 256K 上下文
- OpenAI 兼容 API 服务（http://127.0.0.1:23420/v1），视频/图像输入默认开启

## 适用场景

- 在单张 RX 6800 16GB 等 RDNA2 显卡上本地运行 35B MoE 模型
- 本地启动 OpenAI 兼容接口供客户端接入
- 需要多模态输入（视频/图像）的本地推理场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  Strata tuned for consumer AMD RDNA2 — very fast and fun, but still not very simple.
> L57: notstrata q40             # serve on http://127.0.0.1:23420/v1 (OpenAI-compatible) - video and images on

## 星数曲线

```mermaid
xychart-beta
    title "fgroo/NoTensorStrata 星数(近 13 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 33
    line [5, 7, 11, 13, 14, 17, 18, 20, 24, 28, 29, 31, 31]
```

2026-12-13 5 → 2026-12-26 31（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b9cdbba1494d` · [字段定义](../../DATASET.md)*
