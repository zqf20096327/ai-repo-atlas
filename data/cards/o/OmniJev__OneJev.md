# OmniJev/OneJev

⭐ 308 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/OmniJev/OneJev) · [官网](https://omnijev.github.io/OneJev/) · 组织维护 · 中文 README

**多模态决策模型：对屏幕/图片/视频/文本问题输出校准概率**

基于 Qwen 的多模态 System One 决策模型，提供 0.8B/4B/9B/27B 四种规格（另有基于 Gemma 的 31B 版本），对截图、照片、视频和文本的类型化问题在单次前向传播中返回校准概率。推理可选用自研 Flide 引擎（支持文本/图像/视频）、llama.cpp（GGUF，支持文本/图像）或 Docker 镜像启动 OpenAI 风格以外的 /v1/systemone 服务，API 与 TypeSafe System One 兼容。训练数据 OneJev-Data 公开 94,707 条问题，提供四个规格的微调配置与 torchrun 脚本，采用交叉熵加 Brier 损失。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 0.8B/4B/9B/27B 四种规格，单次前向返回校准概率
- 支持截图、照片、视频、文本四类输入
- Flide/llama.cpp/Docker 三种后端，API 兼容 TypeSafe System One
- 公开训练数据 94,707 条与各规格微调配置（交叉熵+Brier 损失）

## 适用场景

- 对界面截图提出类型化问题并获得校准概率答案
- 用自有数据微调 4B 等规格的决策模型
- 通过 llama.cpp 在本地运行 GGUF 版本

## 场景标签

`多模态` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L17: OneJev is a multimodal System One decision model based on Qwen. It returns calibrated probabilities for
> L18: typed questions about screenshots, photos, videos and text in a single forward pass. Available in 0.8B, 4B, 9B and 
> L46: Choose one backend, then run the Python example below.

## 星数曲线

```mermaid
xychart-beta
    title "OmniJev/OneJev 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 179 --> 319
    line [190, 246, 259, 262, 267, 271, 272, 273, 274, 276, 280, 283, 284, 285, 286, 287, 288, 289, 290, 299, 305, 307, 308, 308]
```

2026-11-07 190 → 2026-12-07 308（+118）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `500648e1f650` · [字段定义](../../DATASET.md)*
