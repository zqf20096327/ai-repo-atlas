# Songjag/Vidsight-YouTube-Analysis-Skill

⭐ 3 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/Songjag/Vidsight-YouTube-Analysis-Skill) · [官网](https://weita.org) · 个人维护

**供 AI agent 用的 YouTube 多模态分析工具包与 MCP 服务器**

Python 工具包和 MCP 服务器，将带时间戳的字幕/STT 语音证据与 OpenCV 采样帧视觉证据合并为一次规范化请求发给配置选定的 LLM 提供方，输出时间线、帧时间戳、分析与证据来源。使用 yt-dlp 获取媒体，限制 500 MB/3600 秒、480p，预算默认 12 张图。提供 stdio MCP 三个类型化工具、CLI 与 Docker 镜像。云端、本地服务器与 GGUF 推理的实测验证状态为 NOT TESTED 或失败，PyPI 发布尚待完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 字幕/STT 与采样帧双证据流，保留原始时间戳并报告实际使用的证据来源
- stdio MCP 服务器提供 watch_video_overview / analyze_video_segment / ask_video_question 三个工具
- 支持 openai/openai_compatible/anthropic/gemini/ollama/gguf 配置化选择，含 LLM_ALLOW_CLOUD 本地化开关
- 197 个离线测试；doctor 命令离线校验配置，--probe 发送合成像素测试图像支持

## 适用场景

- 让 MCP 客户端分析 YouTube 视频的语音与画面内容
- 对视频限定时间段提问屏幕上可见的动作或图表
- 本地离线环境下用 Ollama/GGUF 做不外传的视频分析

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L15: **Vidsight** is a Python toolkit and MCP server for evidence-grounded YouTube
> L63: |Agent integration|MCP server over stdio with three typed tools|

## 星数曲线

```mermaid
xychart-beta
    title "Songjag/Vidsight-YouTube-Analysis-Skill 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `fe9f2e23d2aa` · [字段定义](../../DATASET.md)*
