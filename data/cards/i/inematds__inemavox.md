# inematds/inemavox

⭐ 19 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/inematds/inemavox) · 个人维护

**本地 GPU 语音套件：视频配音、转录、剪辑与下载**

以本地模型为主、在 GPU 上运行的语音处理套件，提供 Web 界面与 REST API：从 YouTube/TikTok 等 1000+ 站点下载视频，用 Whisper/Parakeet 生成 SRT/TXT/JSON 字幕，翻译并配音（Edge TTS/Bark/XTTS/Piper 等引擎，支持语音克隆），按时间戳剪辑或由 LLM 检测病毒式片段。GPU-first 版本要求约 8 GB VRAM；无 GPU 场景需改用其云 API 版本 inemaVOX 2。架构为 Next.js 前端 + FastAPI 后端，Ollama 以 Docker 容器运行。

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

- 配音流水线（10 步）：转录、说话人分离、翻译、TTS/语音克隆、音画同步
- 转录支持 Whisper 与 Parakeet (NVIDIA)，输出 SRT/TXT/JSON
- 剪辑模式支持手动时间戳或 LLM 识别病毒式片段，LLM 后端可切换 Ollama/OpenAI/Groq 等
- 提供 REST API 与 WebSocket 实时进度日志，含 jobs 管理端点

## 适用场景

- 把外语视频本地翻译配音并生成同步字幕
- 批量下载平台视频并转录成字幕文件
- 用 AI 挑选转录中的精彩片段自动生成短视频
- 在不产生 API 费用的前提下做本地语音克隆

## 场景标签

`语音合成` `语音识别` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: Suite de voz com IA local. Dubla, transcreve, corta e baixa videos com modelos rodando direto na GPU — sem custo de 
> L34: |Transcrever|⚙️ IA local (Whisper; opcional, Parakeet)|placa de vídeo; sem ela, processador|no terminal: `INEMA_TRA
> L124: - **Modo Viral (IA)**: LLM analisa a transcricao e identifica os N melhores momentos

## 星数曲线

```mermaid
xychart-beta
    title "inematds/inemavox 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-12-31 19 → 2027-01-02 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `834d5fd1ddc2` · [字段定义](../../DATASET.md)*
