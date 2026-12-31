# PunithVT/ai-avatar-system

⭐ 618 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/PunithVT/ai-avatar-system) · [官网](https://github.com/sponsors/PunithVT) · 个人维护

**自托管实时 AI 数字人平台：照片+声音克隆+唇形同步对话**

开源数字人对话平台：上传人脸照片，经 Whisper 语音识别、LLM 流式生成、TTS 与 MuseTalk 唇形同步视频管线，实时输出会说话的头像视频。支持 Claude/GPT-4o 或经 Ollama/vLLM/LM Studio 接入本地模型，可选 10 秒音频零样本声音克隆（Chatterbox，与 MuseTalk 不同装）。后端 FastAPI、前端 Next.js，含 JWT 认证、Postgres、限流、Prometheus 与测试；提供 Docker 与源码两种部署方式，唇形同步模型约 9 GB，GPU 下约 30 FPS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 照片生成实时唇形同步视频，逐句流式输出
- 零样本声音克隆（10 秒音频，23 种语言，可选）
- 多 LLM 后端：Claude（prompt caching）、GPT-4o、Ollama/vLLM 本地模型
- 支持打断（barge-in）与全本地模式（本地 Whisper/LLM/TTS/存储）

## 适用场景

- 自托管一个可用任意照片对话的数字人
- 构建带认证与多用户的头像对话 Web 服务
- 在 AWS GPU 上一键部署实时数字人

## 场景标签

`语音 Agent` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L28: AvatarAI is an open-source, production-ready platform for building **photorealistic AI avatar conversations**. Uplo
> L35: [mic] → Whisper STT → Claude / GPT / Ollama (streaming) → TTS → MuseTalk lip-sync → [video]

## 星数曲线

```mermaid
xychart-beta
    title "PunithVT/ai-avatar-system 星数(近 21 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 589 --> 620
    line [591, 594, 595, 596, 597, 599, 600, 601, 602, 604, 605, 607, 612, 613, 616, 618, 617, 616, 617, 618, 618]
```

2026-12-02 591 → 2026-12-31 618（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e262cda1d847` · [字段定义](../../DATASET.md)*
