# pulijon/Sttcast

⭐ 29 · Jupyter Notebook · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/pulijon/Sttcast) · 个人维护

**播客 mp3 转写、说话人识别与 RAG 语义检索系统**

面向播客听众与内容管理者的转写套件：以 WhisperX+Pyannote 管线将 mp3 转为带音频播放器的 HTML 与 SRT，自动聚类识别说话人（可通过训练音频匹配真实姓名），统计每人发言时长；转写片段存入 SQLite 与 FAISS，配套 FastAPI RAG 服务与 Flask Web 客户端，支持语义搜索、自动摘要与查询缓存。无本地 GPU 时可经 Automation/ 脚本在 AWS EC2 临时建机处理。Vosk 引擎可在 CPU 上转写，但仅支持西班牙语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WhisperX 转写 + Pyannote 说话人聚类，可经训练音频匹配真实姓名
- 转写片段存 SQLite+FAISS，提供 RAG 语义搜索与时间戳引用
- GPT 自动生成单集摘要并回写 HTML
- AWS EC2 GPU 自动化脚本：创建、处理、销毁两条命令完成

## 适用场景

- 定位某期播客中讨论某话题的具体位置并回听
- 统计访谈节目中各嘉宾的发言时长
- 对整季播客内容做语义问答与自动摘要
- 无本地 GPU 时按需在云端完成批量转写

## 场景标签

`语音识别` `RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: **STTCast** is a comprehensive suite for automatic podcast transcription, speaker identification (diarization), and 
> L9: - **WhisperX Transcription**: Primary transcription engine based on OpenAI Whisper with CUDA acceleration
> L45: #### 3. **RAG Server (sttcast_rag_service)** - Port 5500
> L84: WhisperX is the recommended engine for high-quality transcriptions. It combines:

## 星数曲线

```mermaid
xychart-beta
    title "pulijon/Sttcast 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-12-04 29 → 2027-01-02 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6604636f787c` · [字段定义](../../DATASET.md)*
