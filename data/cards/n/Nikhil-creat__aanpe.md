# Nikhil-creat/aanpe

⭐ 4 · HTML · NOASSERTION · 推送 2026-11-18 · [GitHub](https://github.com/Nikhil-creat/aanpe) · [官网](https://nikhil-creat.github.io/aanpe/) · 个人维护

**火星车地形分割与安全评估引擎，附 AI 聊天机器人**

基于 NASA AI4Mars 数据的火星车地形感知项目：使用 DeepLabV3+ 做地形分割，结合熵值 fail-safe 与基于 LangGraph 的 agentic RAG 提供聊天机器人问答。项目包含 Python 引擎（模型训练/评估/Gradio 应用）、FastAPI 服务、GitHub Pages 展示站点，支持 pip 安装依赖与 Docker 构建运行；聊天机器人需用户自行粘贴 Groq 或 Gemini API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DeepLabV3+ 地形分割模型与 entropy fail-safe 机制
- 基于 LangGraph 的 agentic RAG 聊天机器人
- Gradio 演示与 FastAPI 服务（POST /predict）
- Docker 构建，支持 --gpus all 运行

## 适用场景

- 对火星车地形图像做分割与安全评估
- 通过 /predict 接口提交图像获取预测
- 用聊天机器人询问地形安全相关问题

## 场景标签

`聊天机器人` `RAG` `目标检测` · 领域:对话与助手

## 证据(README 行号)

> L1: # AANPE v4.0 - Mars Rover Perception & Terrain Safety Engine
> L13: cd engine && pip install -r requirements.txt && python model.py && python evaluate.py && python app.py
> L17: Open the site, tap "Rover AI", paste a free Groq or Gemini key (console.groq.com / aistudio.google.com).

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/aanpe 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-04"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-04 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `195d7e9368f1` · [字段定义](../../DATASET.md)*
