# hadagalberto/cortai

⭐ 3 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/hadagalberto/cortai) · 个人维护

**直播自动剪辑工具：捕捉片段、转写打分并发布 YouTube**

cortai 持续监控多个直播流，在磁盘维护缓冲区，结合音频信号与聊天消息选取候选片段；对片段进行语音转写，用 LLM 评估内容并生成标题、hook 与字幕，渲染为带卡拉OK字幕与人脸画中画的竖版视频，可选自动发布 YouTube（OAuth 认证、定时队列、重试与配额管理）。提供终端 CLI 与 Web 面板（端口 8787、密码认证），支持本机 venv 部署与 Docker Compose 两种方式，依赖 FFmpeg/FFprobe（需 libass）。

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

- 音频+聊天信号选取片段，LLM 评分后生成竖版剪辑
- 级联转写链：OpenRouter 为主，Groq/OpenAI 为备选，可切换 faster-whisper 本地后端
- facecam 检测支持 Jev（OpenRouter）与本地 YuNet 两种方式
- YouTube 发布队列：定时窗口、每日上限、失败重试与配额暂停

## 适用场景

- 把 Twitch/YouTube 直播自动剪成竖版 shorts
- 多人同时监控多个频道并集中管理剪辑输出
- 按计划时间批量发布短视频到 YouTube 频道

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: O cortai acompanha várias lives, mantém um buffer em disco e combina sinais de áudio e chat para escolher trechos ca
> L153: Os padrões fornecidos em `config.json` usam `elevenlabs/scribe-v2` para transcrição, `typesafe/jev-1.14` como juiz
> L29: Preencha `OPENROUTER_API_KEY` no `.env`. A configuração fornecida usa essa chave para o juiz Jev, os modelos de tít

## 星数曲线

```mermaid
xychart-beta
    title "hadagalberto/cortai 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8b8100d22f60` · [字段定义](../../DATASET.md)*
