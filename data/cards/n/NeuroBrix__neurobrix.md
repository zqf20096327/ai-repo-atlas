# NeuroBrix/neurobrix

⭐ 72 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/NeuroBrix/neurobrix) · [官网](https://neurobrix.org) · 组织维护

**统一引擎在本地 GPU/CPU 上运行语言、语音、图像、视频模型**

本地模型推理引擎与容器格式：模型以 `.nbx` 容器（计算图、权重、连接方式、运行时默认值）从 hub 导入，由同一引擎通过通用执行流运行语言、语音识别、语音合成、图像与视频扩散等 49 个模型。提供两条计算分支：默认 PyTorch（ATen/cuDNN/cuBLAS）与免 PyTorch 的 Triton 引擎（nbxtensor）。引擎根据硬件画像自动规划组件放置（单卡/多卡/流式/主机卸载），放不下的请求报错并给出数字。支持 serve 常驻守护、多轮 chat、KV 会话缓存，以及 OpenAI 兼容 HTTP API。需要 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个引擎和一个 .nbx 容器格式运行 49 个多模态模型
- 两条独立计算分支：PyTorch 引擎与免 PyTorch 的 Triton 引擎（nbxtensor）
- 根据硬件画像自动计算放置计划，--explain-plan 可打印
- serve --http 提供 OpenAI 兼容 API，非回环地址需 --api-key-file

## 适用场景

- 在没有云 API 的本地 GPU 上运行语言/语音/图像模型
- 多模态模型统一管理，避免每个模型一套 pipeline
- 通过 OpenAI 兼容接口把本地模型接入现有应用
- 在装不下模型的机器上得到明确拒绝并附资源数字而非静默降级

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L6:  Language, speech, image and video models from one engine and one container format.
> L69: - **Two independent compute branches over the same container.** The default branch runs
> L74: - **Placement is computed, not configured.** NeuroBrix reads the machine's devices and
> L228: `neurobrix serve --http` opens an HTTP server that speaks the OpenAI API on the same daemon: the same loaded model

## 星数曲线

```mermaid
xychart-beta
    title "NeuroBrix/neurobrix 星数(近 20 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 47 --> 75
    line [49, 50, 52, 54, 55, 57, 58, 59, 64, 65, 67, 70, 72, 71, 72, 73, 72, 73, 72, 72]
```

2026-11-06 49 → 2026-12-06 72（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `0290ec40e34c` · [字段定义](../../DATASET.md)*
