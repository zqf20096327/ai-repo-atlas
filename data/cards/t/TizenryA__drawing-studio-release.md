# TizenryA/drawing-studio-release

⭐ 201 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/TizenryA/drawing-studio-release) · [官网](https://tizenrya.github.io/drawing-studio-release/) · 个人维护 · 中文 README

**自托管控制面：按需调度 Colab GPU 跑 ComfyUI 生图与私有 LLM**

基于 FastAPI + SQLite WAL + React 的自托管控制面，将常驻本地的管理与资产存储分离：模型权重与产出存 Google Drive，推理时向 Google Colab 按需申请 GPU。提供 6 个工作台，覆盖 ComfyUI 生图/视频（58 个预置工作流）、模型一键下载到 Drive、任务队列与图库管理，并内建 LLM Studio 托管 NInfer 与 llama.cpp 引擎，暴露 OpenAI 兼容 API。支持 Android APK、Windows/macOS 脚本、Docker 与 Termux 部署。需自行配置 GCP OAuth 与 Colab 账号，采用 AGPL-3.0 协议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 控制面、Colab 算力与 Google Drive 存储三者解耦，支持独立双账号授权
- 内建 LLM Studio 托管 NInfer 与 llama.cpp，提供 OpenAI 兼容 /v1/* API
- 预置 58 个工作流（8 个代码原生 + 50 个 JSON），支持双端口 8188/8189 并发
- 92 款公开模型一键下载至 Google Drive 14 类标准目录

## 适用场景

- 在没有本地 GPU 的设备上通过 Colab 生成图片和视频
- 用手机 APK 管理绘图任务与模型库
- 通过 OpenAI 兼容 API 让外部 Coding Agent 调用自托管大模型
- 将模型权重与产出集中存放在自己的 Google Drive

## 场景标签

`图像生成` `推理引擎` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L24: **让轻量化控制面常驻你自己的设备，让资产和权重留在你自己的 Google Drive，只在真正推理时向 Google Colab 按需借用一块 GPU。**
> L29: |**100% 保留原生 ComfyUI + 双推理引擎**|常驻表单映射高频参数（支持 API Format & LiteGraph JSON 导入），魔改连线一键直达 `/comfy/`；同时内建 **LLM Studio**
> L31: |**极简私有、人机共用一队列**|无 PostgreSQL/Redis 依赖，单库 `studio.sqlite3` 持久化；网页 UI 与 OpenAI 兼容 `/v1/*`（生图 + 对话 + Responses API）共

## 星数曲线

```mermaid
xychart-beta
    title "TizenryA/drawing-studio-release 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 196 --> 201
    line [197, 200, 200]
```

2026-12-31 197 → 2027-01-02 200（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `96be7ee435f0` · [字段定义](../../DATASET.md)*
