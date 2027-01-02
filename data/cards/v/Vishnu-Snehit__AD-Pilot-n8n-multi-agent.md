# Vishnu-Snehit/AD-Pilot-n8n-multi-agent

⭐ 3 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Vishnu-Snehit/AD-Pilot-n8n-multi-agent) · 个人维护

**多 Agent 系统将电商商品数据生成短视频广告并发布**

基于 n8n 工作流的多 Agent 系统：2 个 supervisor agent 协调 5 个子 Agent（含 1 个训练好的 ML 模型），完成商品洞察、广告脚本、字幕生成与合规检查，再经 Remotion 引擎渲染竖版短视频，人工审批后发布到 YouTube Shorts 与 Facebook。技术栈含 Google Gemini、scikit-learn、FastAPI、edge-tts、PostgreSQL、Telegram，提供 Docker Compose 4 服务部署。面向需要自动化商品广告视频制作的电商从业者与开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2 个 supervisor agent 协调 5 个子 Agent 的多 Agent 架构
- 含 1 个训练好的 ML 参与度预测模型（scikit-learn）
- Remotion 视频引擎渲染竖版短视频
- 人工审批后发布到 YouTube Shorts 与 Facebook

## 适用场景

- 将电商商品目录批量转为短视频广告
- 自动生成广告脚本与字幕并通过合规检查
- 人工把关后自动发布到 YouTube Shorts/Facebook

## 场景标签

`多智能体` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L3: A multi-agent AI system that turns an e-commerce product catalogue into short vertical video ads and publishes them 
> L5: `2 supervisor agents` · `5 sub-agents (1 trained ML model)` · `2 n8n workflows` · `4 Docker services`
> L16: n8n · Google Gemini · scikit-learn · FastAPI · Remotion · edge-tts · PostgreSQL · Telegram · Docker Compose

## 星数曲线

```mermaid
xychart-beta
    title "Vishnu-Snehit/AD-Pilot-n8n-multi-agent 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `3af3605e2614` · [字段定义](../../DATASET.md)*
