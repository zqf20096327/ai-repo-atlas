# LlmKira/novelai-python

⭐ 53 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/LlmKira/novelai-python) · [官网](https://novelai.net) · 个人维护

**访问 NovelAI API 的 Python SDK：生成图片/文本**

基于 Pydantic 构建的 NovelAI API 客户端 SDK，目标是通过合法请求封装访问 NovelAI 服务。支持 NovelAI Diffusion V5/V4.5 系列图像生成（含参考图、透明背景、Upscale、流式生成）、OpenAI 兼容文本 API、token 编解码、Anlas/订阅用量监控；可选 Prometheus/VictoriaMetrics 指标与本地图片额度限制器。要求 Python>=3.12，通过 PyPI 安装。作者声明与 NovelAI 无关联，且项目处于非活跃维护状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 NovelAI Diffusion V5/V4.5 图像生成模型与流式输出
- 支持 OpenAI 兼容文本 API（/oa/v1）与 Llama3/CLIP/T5 token 编解码
- 可选 Prometheus/VictoriaMetrics 指标与本地每日图片额度限制
- 从图片元数据重建请求（GenerateImageInfer.from_metadata）

## 适用场景

- 在 Python 程序中调用 NovelAI API 生成动漫风格图片
- 监控 Anlas 余额、Opus 用量与每日图片额度
- 为图像生成请求接入 Prometheus 指标采集

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L17: ✨ NovelAI api python sdk with Pydantic, modern and user-friendly.
> L19: The goal of this repository is to use Pydantic to build legitimate requests to access
> L30: - **NovelAI Diffusion V5** family: `nai-diffusion-5-full`, `-full-medium` (fast, 14 steps), `-curated` and their

## 星数曲线

```mermaid
xychart-beta
    title "LlmKira/novelai-python 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-10", "2026-12-23", "2026-12-24"]
    y-axis "stars" 49 --> 54
    line [50, 51, 52, 53, 53]
```

2026-11-25 50 → 2026-12-24 53（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `2d4aeb6a1e16` · [字段定义](../../DATASET.md)*
