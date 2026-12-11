# yuutaro/livedeck

⭐ 6 · Python · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/yuutaro/livedeck) · [官网](https://pypi.org/project/livedeck/) · 个人维护

**本地优先的实时面试提词卡：分离声道转写并给出带出处的要点**

面向求职面试场景的桌面应用：以双声道采集系统回环（面试官）与麦克风（本人）音频，实时分离说话人并转写，随后经清洗合并、意图分类与主题路由，检索用户预先索引的简历/项目笔记，流式输出带精确来源引用的谈话要点。支持本地离线 STT（GPU/CPU）或 OpenAI 兼容转写 API，LLM 端点可任选云端或本地服务。不自动发言或发送消息，仅作只读提词显示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双声道硬件级说话人分离（Linux PipeWire/PulseAudio、Windows WASAPI）
- 要点带 file:L12–L28 形式的精确来源引用，基于用户自有材料索引
- 本地离线 STT（Qwen3-ASR、Whisper Large V3 Turbo、Kotoba-Whisper）或 OpenAI 兼容 API
- 本地会话不落盘保存音频，API key 存于系统凭据库

## 适用场景

- 面试前索引简历与准备笔记，实时获取带出处的应答要点
- 完全离线环境下做隐私转写与本地 LLM 应答
- 回放已录制会话并做检索/意图离线基准评估

## 场景标签

`RAG` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L21: - **Grounded in your own materials** — Indexes your resume, project notes, and preparation documents into structure
> L24: - **Flexible STT & LLM backends** — Run speech-to-text completely offline on your GPU/CPU (**Qwen3-ASR**, **Whisper
> L37:     D --> E["Retrieval + Responder<br/>(Talking Points & Citations)"]

## 星数曲线

```mermaid
xychart-beta
    title "yuutaro/livedeck 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-10 6 → 2026-12-11 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `9fc212d04947` · [字段定义](../../DATASET.md)*
