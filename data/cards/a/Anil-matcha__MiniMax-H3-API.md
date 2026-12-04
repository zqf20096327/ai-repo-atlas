# Anil-matcha/MiniMax-H3-API

⭐ 57 · Python · MIT · 推送 2026-11-11 · [GitHub](https://github.com/Anil-matcha/MiniMax-H3-API) · [官网](https://muapi.ai/minimax-h3) · 个人维护

**访问 MiniMax H3 视频/图像生成 API 的 Python SDK**

封装 Muapi 上 MiniMax H3 视频生成端点的 Python SDK，基于 requests 构建，支持文本生成视频、图像驱动视频动画、多模态参考生成视频、首尾帧引导，以及通过 REST 调用 MiniMax H3 图像 API 的文本生成图像（支持 13 种宽高比、1K–4K 分辨率）。采用提交-轮询-异步工作流，任务结果经 Muapi result 端点读取。使用单一 Muapi API key，需 Python 3.9+，MIT 许可。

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

- 文本/图像/参考/首尾帧四种视频生成工作流封装
- H3 Image API 文本生成图像 REST 示例（1K/2K/4K、13 种宽高比）
- 提交-轮询异步工作流，兼容 webhook
- first_last_frame() 兼容别名映射到 image_to_video()

## 适用场景

- 在 Python 项目中批量生成 MiniMax H3 视频
- 把静态图片做成带镜头运动的视频
- 用文本提示生成 2K/4K 分辨率图像

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: Python SDK for the **MiniMax H3 API** on Muapi, with a REST example for the **MiniMax H3 Image API**. Generate video
> L34: - Simple Python client built on `requests`

## 星数曲线

```mermaid
xychart-beta
    title "Anil-matcha/MiniMax-H3-API 星数(近 5 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-12-04"]
    y-axis "stars" 54 --> 58
    line [56, 55, 56, 57, 57]
```

2026-11-01 56 → 2026-12-04 57（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `0d2c880458cb` · [字段定义](../../DATASET.md)*
