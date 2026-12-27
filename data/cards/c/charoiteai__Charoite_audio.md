# charoiteai/Charoite_audio

⭐ 17 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/charoiteai/Charoite_audio) · [官网](https://github.com/charoiteai/Charoite_audio/releases/latest) · 组织维护 · 中文 README

**Mac 本地会议助手：转录、说话人分离并自更新知识图谱**

运行于 Apple Silicon Mac 的会议助手：通过麦克风与系统音频（无 bot 入会）实时转录（GigaAM/Parakeet/SenseVoice/Whisper）、做说话人分离并实时标注，支持会中问答与提示；会后生成分层输出（Summary/Minutes/Debrief/Transcript），并以 Markdown 节点与本地 SQLite 索引构建跨会议知识图谱，兼容 Obsidian 浏览。默认全部本地运行（Ollama + ONNX），五个云端权限开关默认关闭；提供 DMG 安装包与源码运行两种方式，并提供 MCP server 暴露会议与记忆只读工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认 100% 本地：转录、分离、LLM 摘要均在机器上完成，无遥测与账号
- 实时说话人标签 + 会后离线重分段的逐说话人段落
- 跨会议知识图谱：Markdown 节点 + 可重建的本地 SQLite 索引，兼容 Obsidian
- 内置 MCP server 暴露实时会议状态与只读记忆检索工具

## 适用场景

- 本地记录会议并按说话人生成逐字稿与纪要
- 把历次会议的人物、决策、议题沉淀成可检索知识图谱
- 对隐私敏感、不希望会议音频上云的团队沟通

## 场景标签

`知识库管理` `知识图谱` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L5: **Local-first AI meeting assistant with speaker diarization and a self-updating knowledge graph. Meeting processing 
> L24: - **100% local by default.** Audio, transcription (streaming Silero VAD + GigaAM v4 int8 for Russian), diarization,

## 星数曲线

```mermaid
xychart-beta
    title "charoiteai/Charoite_audio 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-07", "2026-12-10", "2026-12-22", "2026-12-27"]
    y-axis "stars" 15 --> 18
    line [16, 17, 16, 17, 17]
```

2026-11-28 16 → 2026-12-27 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `232dc2afada0` · [字段定义](../../DATASET.md)*
