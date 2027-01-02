# Anil-matcha/MiniMax-H3-API

⭐ 57 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Anil-matcha/MiniMax-H3-API) · [官网](https://muapi.ai/minimax-h3) · 个人维护

**开发者的 MiniMax H3 视频/图像生成 Python SDK**

封装 Muapi 上 MiniMax H3 视频 API 的 Python 客户端（基于 requests），提供文生视频、图生视频、多模态参考生视频及首尾帧引导等异步工作流（提交、轮询、webhook），另附用同一 API key 通过 REST 调用 MiniMax H3 Image 文生图端点的示例。面向需要在应用中接入该生成 API 的 Python 开发者，依赖 Muapi 平台与 API key，MIT 许可，Python 3.9+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种视频生成工作流：text-to-video / image-to-video / reference-to-video
- 异步任务提交、轮询与 webhook-ready 流程封装
- H3 Image 文生图 REST 示例，支持 13 种比例与 1K–4K 分辨率
- pip 安装，客户端仅依赖 requests

## 适用场景

- 在 Python 应用中生成带音频的 2K 视频
- 将静帧图片动画化或用首尾帧控制镜头
- 用文生图 API 批量生成产品宣传图像

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: Python SDK for the **MiniMax H3 API** on Muapi, with a REST example for the **MiniMax H3 Image API**. Generate video
> L36: - Simple Python client built on `requests`

## 星数曲线

```mermaid
xychart-beta
    title "Anil-matcha/MiniMax-H3-API 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 56 --> 58
    line [57, 57]
```

2026-12-04 57 → 2027-01-02 57（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `cc6f24d95a91` · [字段定义](../../DATASET.md)*
