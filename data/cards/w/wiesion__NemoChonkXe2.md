# wiesion/NemoChonkXe2

⭐ 5 · C++ · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/wiesion/NemoChonkXe2) · 个人维护

**在 Intel Arc Xe2 GPU 上运行 NemoChonk 95B 模型的推理引擎**

为 Mistral NemoChonk-Nano-95B-A7B-Preview 与 Intel Arc Battlemage GPU 单一组合构建的推理引擎与 OpenAI 兼容服务器。机制上把 47.9 GB 路由专家放入 pinned 系统内存，VRAM 存放 8-bit 稠密权重与 KV 缓存并缓存高频专家，未缓存专家经 CPU AVX-512 计算；支持 1–4 卡分层切分、连续批处理、paged FP8 KV、前缀缓存与 MTP 投机解码。提供 Docker 构建路径、probe/plan/benchmark 等工具集与测试脚本。限制：仅支持该型号与该 GPU 家族，需 Linux xe 驱动（≥6.17）、64 GB 起系统内存与 AVX-512。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 1–4 张 Arc Battlemage 卡，专家权重卸载至 pinned 系统内存
- OpenAI 兼容 API：流式、tools/tool_calls、reasoning_effort、JSON schema、图像输入
- 多会话服务：连续批处理、paged FP8 KV、跨会话前缀缓存
- 附带 nemo_probe/nemo_plan/nemo_run 等诊断与基准工具

## 适用场景

- 在 Arc Pro B50–B70 卡上本地部署 NemoChonk-Nano-95B 模型
- 为 agent 工作负载提供多会话推理服务
- 对 Battlemage GPU 上的推理性能做探测与基准测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A purpose-built inference engine and OpenAI-compatible server for
> L13: - **Multi-session serving** built for agent workloads: continuous batching, paged FP8 KV, and a
> L107: |`nemo_serve`|OpenAI-compatible server|

## 星数曲线

```mermaid
xychart-beta
    title "wiesion/NemoChonkXe2 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-21 3 → 2027-01-01 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `08dbae3998e1` · [字段定义](../../DATASET.md)*
