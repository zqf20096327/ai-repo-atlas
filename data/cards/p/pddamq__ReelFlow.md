# pddamq/ReelFlow

⭐ 105 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/pddamq/ReelFlow) · 个人维护 · 中文 README

**给短视频创作者的本地化 AI 视频解析、切片与多平台发布工具**

自托管的本地 WebUI 应用，覆盖从视频链接/本地文件解析、字幕提取（faster-whisper，自动 CUDA/CPU 回退）、爆款钩子分析与脚本改写、直播录制与 9:16 竖屏切片，到多平台定时发布的完整流程；同时内置 8 个 MCP 工具供 Claude Desktop/Cursor 等 agent 客户端编排调用。无付费 API key 也可用 FFmpeg 与启发式分析运行演示流水线；平台账号经浏览器扫码或抖音官方 OpenAPI v2 发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 视频字幕提取与爆款度 5 轴评分、3 个改写脚本、SRT 编辑器
- 直播录制后按弹幕峰值切出 9:16 竖屏片段（可烧录字幕）
- 内置 MCP Server，8 个工具供 Claude Desktop/Cursor/Dify/n8n 调用
- 浏览器扫码 + 抖音官方 OpenAPI v2 双通道发布与定时队列

## 适用场景

- 粘贴爆款视频链接，拆解开头 3 秒钩子并生成改写脚本
- 录制直播并自动切出竖屏高光片段发布到多个平台
- 通过 AI agent 一句话完成解析—转录—切片—排期全流程
- 一个人管理 6 个平台的账号绑定与定时发布

## 场景标签

`语音识别` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L19: In plain English: **ReelFlow is a free, self-hosted AI short-video factory that runs directly on your PC or home NA
> L23: **ReelFlow unifies the entire pipeline into one sleek local WebUI — plus a native MCP Server for AI Agents:**
> L67: 1. **Viral Breakdown & Script Rewriting**: Paste a video link or upload an MP4 → extract timestamped subtitles (edi

## 星数曲线

```mermaid
xychart-beta
    title "pddamq/ReelFlow 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 31 --> 111
    line [37, 64, 105, 105]
```

2026-12-05 37 → 2026-12-08 105（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `fdb801228828` · [字段定义](../../DATASET.md)*
