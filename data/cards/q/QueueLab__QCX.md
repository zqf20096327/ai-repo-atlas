# QueueLab/QCX

⭐ 23 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/QueueLab/QCX) · [官网](https://www.core.queue.cx) · 组织维护 · 中文 README

**面向情报分析人员的对话式地理空间智能平台**

基于 Next.js 与 Mapbox GL 构建的行星副驾驶/地理空间智能平台：用户可通过多轮对话查询坐标、搜索 SkyFi 卫星影像、访问 Google AlphaEarth 64 维时序卫星嵌入（2017-2024，10m 分辨率）、获取时区上下文与位置新闻，并由 Agent 直接操作地图工具。模型请求按任务在 xAI、Gemini、AWS Bedrock、OpenAI 间路由，视觉载荷自动转给视觉模型。要求配置多个外部 API 密钥（SkyFi、Tavily、GCP 等），采用 CC BY-NC 4.0 或 Apache 2.0 双许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话式 Agent 直接操作地图：平移、查询坐标、检查位置
- SkyFi 卫星影像 OAuth 2.1 认证与 WKT 多边形 AOI 查询
- AlphaEarth 卫星嵌入的 GCS 范围请求与反量化读取
- 模型请求在 xAI/Gemini/Bedrock/OpenAI 间按配置路由

## 适用场景

- 通过对话检索并分析指定区域的卫星影像
- 将卫星观测异常与近一周当地新闻关联分析
- 按坐标获取年度多传感器时序嵌入数据

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L15: **Quality Computer Experience (QCX)** is a production-ready, cloud-optimized **Planetary Copilot and Geospatial Int
> L19: ### 1. Planetary Copilot (Generative AI/UI)
> L21: - **Unified Provider Routing**: Seamlessly shifts requests between xAI (Grok-3-mini, Grok-2-vision), Google Gemini 

## 星数曲线

```mermaid
xychart-beta
    title "QueueLab/QCX 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-26", "2026-12-31"]
    y-axis "stars" 20 --> 24
    line [21, 23, 23]
```

2026-12-01 21 → 2026-12-31 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `66bcd5786fdd` · [字段定义](../../DATASET.md)*
