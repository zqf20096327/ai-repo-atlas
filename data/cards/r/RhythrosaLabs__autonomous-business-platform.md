# RhythrosaLabs/autonomous-business-platform

⭐ 10 · Python · 推送 2026-10-14 · [GitHub](https://github.com/RhythrosaLabs/autonomous-business-platform) · [官网](https://otto-mate.streamlit.app) · 组织维护

**自托管 AI 商务自动化套件：生成营销内容与管理电商流程**

以 Streamlit 为前端、FastAPI 为后端、Ray 做并行任务处理的自托管平台，面向经营数字业务的个人或团队。功能覆盖 21 个标签页与 70 个服务模块：一键生成 6 资产营销活动、产品与样机管理（对接 Printify/Shopify）、多模态内容生成（图像/视频/文本/语音/音乐）、邮件外联、社媒多平台发布、n8n/ComfyUI 工作流导入、浏览器自动化及任务监控。AI 调用依赖外部 API key（Replicate、Anthropic 等），本平台本身不托管模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100+ 模型接入覆盖图像（FLUX/SDXL）、视频（Kling/Luma）、文本（Claude/GPT-4）、语音（ElevenLabs）、音乐（Suno）
- Otto AI 多智能体助手支持斜杠命令并可直接创建活动/产品/内容
- Ray 并行处理用于活动生成与任务队列，附带 Ray Dashboard
- 工作流导入支持 n8n JSON、ComfyUI 节点、Zapier webhook

## 适用场景

- 一键生成包含产品页、广告、社媒帖、邮件、视频的完整营销活动
- 同步并批量管理 Printify/Shopify 商品与样机图
- 多平台定时发布内容并追踪各平台数据
- 导入 n8n/ComfyUI 工作流做自动化执行

## 场景标签

`多智能体` `浏览器自动化` `工作流自动化` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L29: The Autonomous Business Platform is a **production-ready, self-hosted AI business automation suite** that combines:
> L31: - **100+ AI models** from Replicate, OpenAI, Anthropic, and more
> L347: - Anthropic API - For Claude/Otto AI

## 星数曲线

```mermaid
xychart-beta
    title "RhythrosaLabs/autonomous-business-platform 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `172d8b0a2d4e` · [字段定义](../../DATASET.md)*
