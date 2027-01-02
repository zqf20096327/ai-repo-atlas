# LlmKira/novelai-python

⭐ 54 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/LlmKira/novelai-python) · [官网](https://novelai.net) · 个人维护

**调用 NovelAI API 的 Python SDK：生成图像/文本**

基于 Pydantic 构建的 NovelAI API Python SDK，目标是以合法请求结构访问 NovelAI 的图像生成、文本生成与语音生成端点。支持 NovelAI Diffusion V4.5/V5 系列模型、图像流式生成、角色参考、放大、重绘、OpenAI 兼容文本端点（/oa/v1）、令牌编码解码，以及 Anlas/订阅用量监控；可选 Prometheus/VictoriaMetrics 指标与本地每日图片预算限制器。要求 Python >= 3.12，通过 pip 安装，示例在 playground 目录。维护者声明处于非活跃维护状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 NovelAI Diffusion V4.5/V5 全系列及 inpainting 变体的请求构建
- 图像流式生成：request_stream 逐帧返回中间预览与最终图
- 可选 Prometheus/VictoriaMetrics 指标与本地每日图片预算限制器
- OpenAI 兼容文本 API（/oa/v1）与图片元数据重建请求

## 适用场景

- 在 Python 中调用 NovelAI 生成动漫风格图像
- 监控 Anlas 余额与 Opus 用量并控制每日生成预算
- 为批量生成任务接入请求限速、重试与指标采集

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L17: ✨ NovelAI api python sdk with Pydantic, modern and user-friendly.
> L19: The goal of this repository is to use Pydantic to build legitimate requests to access
> L10: >Due to various considerations, such as NovelAI's confusing project architecture and "can't learn anything from it"

## 星数曲线

```mermaid
xychart-beta
    title "LlmKira/novelai-python 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-23", "2026-12-26", "2027-01-02"]
    y-axis "stars" 50 --> 55
    line [51, 52, 53, 54, 54]
```

2026-12-03 51 → 2027-01-02 54（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `111204dca6e4` · [字段定义](../../DATASET.md)*
