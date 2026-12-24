# wanglongxiao/seedance-drama-maker

⭐ 22 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/wanglongxiao/seedance-drama-maker) · 个人维护 · 中文 README

**一句话生成电影级 AI 短剧的多 Agent 制作引擎**

基于 FastAPI + WebSocket 的多 Agent AI 视频制作系统，支持文字、图片或语音输入，流水线覆盖剧本生成（ScriptAgent）、参考图库（ImageAgent）、分镜视频生成（VideoAgent，SeeDance-2.5，单镜头 5–30 秒、最多 50 参考输入）、AI 审核（VideoReviewAgent）与 FFmpeg 合成（MergeAgent）。依赖 BytePlus 云服务：ModelArk 模型、Seed-Speech 语音识别、TOS 对象存储与虚拟素材库，需在 .env 配置 API key、AK/SK，本地与 veFaaS 云端均可部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Agent 全自动流水线：剧本→参考图→分镜视频→审核→合成
- SeeDance-2.5 分镜视频：单镜头 5–30 秒、50 参考输入、14 种语言、原生音画同步
- 角色装扮图与布景时间/天气状态变体跨分镜一致性管理
- 支持问题片段剪除、局部补拍、成片复审与项目资源清理

## 适用场景

- 一句话自动生成短剧、漫剧或广告视频
- 输入参考图片控制角色与场景跨镜头一致
- 通过录音口述创作需求生成视频
- 部署到云端 veFaaS 提供多项目视频生成服务

## 场景标签

`多智能体` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L19: - 🤖 **多 Agent 全自动流水线**：剧本 → 参考图库 → 角色装扮/布景状态变体 → 分镜视频生成与审核 → 长视频合成，一站式闭环。
> L23: 多 Agent AI 视频制作系统，支持文字、图片或语音输入，自动或手动生成短剧、漫剧与广告，可在本地和云端运行。
> L71:  用于分镜视频生成，支持单镜头 5–30 秒、最多 50 个参考输入、14 种语言原生对白与原生音画同步。

## 星数曲线

```mermaid
xychart-beta
    title "wanglongxiao/seedance-drama-maker 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-25 22 → 2026-12-24 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `dec7b2608e1b` · [字段定义](../../DATASET.md)*
