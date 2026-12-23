# 686f6c61/NaN-Open-WebUI

⭐ 41 · HTML · MIT · 推送 2026-12-22 · [GitHub](https://github.com/686f6c61/NaN-Open-WebUI) · 个人维护

**自托管 Docker 版 ChatGPT 式网页界面，预配置接入 NaN 模型目录**

将 Open WebUI 预配置为连接 NaN API（api.nan.builders）的开箱即用镜像：用户填入自己的 API key 即可通过 Docker Compose 或 GHCR 单容器运行。功能覆盖聊天、视觉、语音（kokoro 朗读、whisper 听写）、文档 RAG（qwen3-embedding + rerank）、图像生成与编辑、网页搜索（内置 SearXNG）、多用户管理及含 39 个 skills 的隔离终端。数据留在本机，界面免费开源；推理计费走用户的 NaN 账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预配置 Open WebUI 镜像，一条 docker compose 命令部署
- 统一前端接入 NaN 全部模型：聊天、whisper 转写、kokoro 语音、embeddings、图像生成
- 内置 SearXNG 网页搜索（无需 API key）与文档 RAG 混合检索
- 多用户角色管理（admin/user/pending）与 .env 配置化

## 适用场景

- 团队或社区自建共享的多模型聊天服务
- 在本地保留聊天记录与账户数据的前提下使用云端模型
- 基于自有文档搭建带引用来源的 RAG 问答
- 隔离容器中让模型生成文档、网页、图表等内容

## 场景标签

`聊天机器人` `RAG` `图像生成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L19: Una interfaz web tipo ChatGPT (Open WebUI)
> L46: - **Open WebUI** (la UI self-hosted de referencia) preconfigurada para NaN, publicada

## 星数曲线

```mermaid
xychart-beta
    title "686f6c61/NaN-Open-WebUI 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-21", "2026-12-23"]
    y-axis "stars" 39 --> 42
    line [40, 41, 41]
```

2026-11-24 40 → 2026-12-23 41（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `e9a51bc789ef` · [字段定义](../../DATASET.md)*
