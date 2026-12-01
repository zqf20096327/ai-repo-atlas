# NVIDIA/xr-ai

⭐ 110 · Python · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/NVIDIA/xr-ai) · [官网](https://nvidia.github.io/xr-ai/) · 组织维护

**NVIDIA 开源 XR 实时多模态对话 AI 基础框架**

面向 NVIDIA CloudXR 生态的开源基础项目：通过共享 media hub 连接 web、Android、iOS/visionOS 与原生客户端，接入 GPU 加速的 AI 服务与可调用工具的 agent，可选 CloudXR 远程渲染。agent 能感知参与者所见所闻，调用原生工具并返回音频或数据。仓库含 agent SDK、可运行 agent 栈、平台客户端与模型服务，当前为公开 beta，API 与行为可能变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 连接多平台客户端与共享 media hub 的多模态实时对话架构
- agent 可感知参与者视角、调用原生工具并返回音频/数据
- 提供多个可运行样本：VLM 问答、路由对话、流程指导、CloudXR 场景操控等
- 包含 coding-agent skills 与基于源码树的应用构建流程

## 适用场景

- 在 VR/AR 头显客户端中接入语音+视觉的对话 agent
- 构建基于摄像头画面的视觉问答与提醒应用
- 用语音驱动 CloudXR 远程渲染场景操作

## 场景标签

`Agent 框架` `多模态` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: Agentic AI for XR — an open-source foundation for multimodal, real-time
> L6: XR AI connects web, Android, iOS/visionOS, and native clients to a shared media
> L34: Build an application in the XR AI source tree so its unpublished SDK

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/xr-ai 星数(近 10 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-01"]
    y-axis "stars" 98 --> 111
    line [99, 100, 101, 99, 103, 104, 106, 108, 110, 110]
```

2026-10-28 99 → 2026-12-01 110（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `486c76033ef3` · [字段定义](../../DATASET.md)*
