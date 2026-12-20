# fgroo/NoTensorStrata

⭐ 20 · C++ · MIT · 推送 2026-12-19 · [GitHub](https://github.com/fgroo/NoTensorStrata) · 个人维护

**面向消费级 AMD RDNA2 显卡的本地 LLM 推理服务运行时**

上游 Strata 的一个 fork，针对消费级 AMD RDNA2（gfx1030，如 RX 6800 16 GB）调优的本地推理运行时。支持三个模型（Qwen4-35B-A3B、Qwen3.8-Flash-Next、Inkling-2-Mini），通过 `notstrata` CLI 完成交互式下载（固定 Hugging Face commit、SHA-256 校验）、构建配置与启动，以 OpenAI 兼容接口在 127.0.0.1:23420/v1 提供服务。新增 RDNA2 内核、DFlash2 推测解码、默认 256K 上下文与 nvfp4 KV cache（可选 `--kv fp16` 恢复精确缓存），视频与图像输入默认开启。README 以可复现基准协议（gate）报告 tok/s 与 VRAM 峰值。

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

- RDNA2 定制内核：EXPDEC 专家核、IQ1/IQ2 专家族、Wave32 DFlash2 Q4 GEMM，逐量化位级一致校验
- DFlash2 推测解码（由验证器决定每个 token，构造上无损）与 q40 默认 256K 上下文（q40-512k/q40-1m 预设）
- OpenAI 兼容本地服务接口，视频/图像输入默认开启，支持 file:// 与 base64
- 交互式 setup CLI：量化选择、显存成本说明、固定 commit 下载与 SHA-256 校验

## 适用场景

- 在 RX 6800 等消费级 RDNA2 显卡上本地运行大参数 MoE 模型
- 本地搭建 OpenAI 兼容接口供 agent 流量调用
- 需要视频/图像多模态输入的本地推理
- 按预设量化方案在 16 GB VRAM 内控制显存占用

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L3:  Strata tuned for consumer AMD RDNA2 — very fast and fun, but still not very simple.
> L56: notstrata q40             # serve on http://127.0.0.1:23420/v1 (OpenAI-compatible) - video and images on

## 星数曲线

```mermaid
xychart-beta
    title "fgroo/NoTensorStrata 星数(近 8 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 4 --> 21
    line [5, 7, 11, 13, 14, 17, 18, 20]
```

2026-12-13 5 → 2026-12-20 20（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `a07f80af9d38` · [字段定义](../../DATASET.md)*
