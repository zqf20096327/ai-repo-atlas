# NeuroBrix/neurobrix

⭐ 72 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/NeuroBrix/neurobrix) · [官网](https://neurobrix.org) · 组织维护

**本地 GPU 推理引擎：单引擎运行语言/语音/图像/视频模型**

本地推理运行时：将模型打包为 .nbx 容器（计算图、权重、运行时默认值），通过统一引擎运行语言、语音、图像与视频模型，hub 提供 54 个模型。含两条计算分支：PyTorch 分支与基于自研 nbxtensor/Triton 内核的免 PyTorch 分支；根据硬件画像自动规划组件放置（单卡/多卡/流式/主机卸载），放不下的请求带数据拒绝。支持 serve 常驻、chat 多轮对话、KV 缓存与会话压缩、OpenAI 兼容 API。需 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 .nbx 容器格式与统一引擎运行 54 个多模态模型
- Triton 引擎无需 PyTorch，内核设置按 GPU 类别对照 float64 参考认证
- 按硬件画像自动计算放置计划，--explain-plan 可打印被拒方案
- 会话 KV 缓存、超限压缩与 OpenAI 兼容 API

## 适用场景

- 在没有云 API 的自有 GPU 上运行语言与多模态模型
- 同一套流程管理语音识别、TTS、图像与视频生成模型
- 在显存不足的机器上把模型部分卸载到主机内存运行

## 场景标签

`推理引擎` `图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L6:  Language, speech, image and video models from one engine and one container format.
> L63: - **One engine and one container format for every family it runs.** A model is shipped as
> L70: - **Two independent compute branches over the same container.** The default branch runs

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f529f51ed22a` · [字段定义](../../DATASET.md)*
