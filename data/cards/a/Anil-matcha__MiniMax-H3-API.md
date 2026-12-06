# Anil-matcha/MiniMax-H3-API

⭐ 57 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Anil-matcha/MiniMax-H3-API) · [官网](https://muapi.ai/minimax-h3) · 个人维护

**开发者的 MiniMax H3 视频/图像生成 API Python SDK**

封装 Muapi 上 MiniMax H3 系列端点的 Python 客户端：提供文生视频、图生视频（含首尾帧引导）、多模态参考生成视频三类工作流，并给出通过 REST 调用 MiniMax H3 Image 文生图的示例（支持 13 种宽高比、1K–4K 分辨率）。任务采用提交、轮询与 webhook 的异步流程，客户端基于 requests 构建，依赖一个 Muapi API key。安装方式为 pip 或源码，MIT 许可。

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

- 文生视频、图生视频、多模态参考生成视频三类工作流封装
- 异步任务提交、轮询与 webhook-ready 流程
- H3 Image 文生图 REST 示例（13 种宽高比，1K/2K/4K）
- first_last_frame() 兼容别名映射到新端点

## 适用场景

- 在 Python 应用中接入 MiniMax H3 生成视频
- 用一张静帧图生成动画或指定首尾帧的过渡视频
- 通过 REST 端点生成高分辨率文生图

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: Python SDK for the **MiniMax H3 API** on Muapi, with a REST example for the **MiniMax H3 Image API**. Generate video
> L34: - Submit, poll, and webhook-ready asynchronous workflow

## 星数曲线

```mermaid
xychart-beta
    title "Anil-matcha/MiniMax-H3-API 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-12-06"]
    y-axis "stars" 54 --> 58
    line [55, 56, 57, 57]
```

2026-11-06 55 → 2026-12-06 57（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `81d12a3771e6` · [字段定义](../../DATASET.md)*
