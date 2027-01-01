# PunithVT/ai-avatar-system

⭐ 618 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/PunithVT/ai-avatar-system) · [官网](https://github.com/sponsors/PunithVT) · 个人维护

**自托管数字人平台：上传照片与克隆声音实时对话**

开源、可自托管的 AI 数字人平台：用户上传一张人脸照片并语音对话，系统经 Whisper 语音识别、LLM 流式回复、TTS、MuseTalk 唇形同步生成视频返回，首视频块可在模型回复结束前播放。支持 Claude/GPT-4o/Ollama/vLLM/LM Studio 多后端，10 秒音频零样本语音克隆（与 MuseTalk 不同装）。提供 Docker、源码两种安装方式与 AWS GPU 一键部署脚本，含 JWT 认证、会话历史、限流与测试。语音克隆与唇形同步目前不能同时启用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 照片+语音克隆驱动的实时唇形同步视频对话管线
- 多 LLM 后端：Claude（prompt caching）、GPT-4o、Ollama/vLLM/LM Studio 本地模型
- Barge-in 打断：对话中说话即让数字人让位
- Docker 一键启动与 AWS g5.xlarge 一键部署脚本

## 适用场景

- 上传一张照片与数字人实时视频对话
- 录制 10–60 秒音频克隆自己的声音
- 在 AWS GPU 上部署多用户数字人 Web 服务

## 场景标签

`语音 Agent` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L28: AvatarAI is an open-source, production-ready platform for building **photorealistic AI avatar conversations**. Uplo
> L35: [mic] → Whisper STT → Claude / GPT / Ollama (streaming) → TTS → MuseTalk lip-sync → [video]
> L90: |🤖 **LLM Backends**|Claude (prompt-cached) · GPT-4o · **Ollama / vLLM / LM Studio (local, free)**|

## 星数曲线

```mermaid
xychart-beta
    title "PunithVT/ai-avatar-system 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 592 --> 620
    line [594, 595, 596, 597, 599, 600, 601, 602, 604, 605, 607, 612, 613, 616, 618, 617, 616, 617, 618, 618]
```

2026-12-03 594 → 2027-01-01 618（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `718484a5e4cc` · [字段定义](../../DATASET.md)*
