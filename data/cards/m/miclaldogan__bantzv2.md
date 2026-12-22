# miclaldogan/bantzv2

⭐ 19 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/miclaldogan/bantzv2) · 个人维护

**Linux 本地运行的个人 AI 管家：语音、记忆、定时任务与桌面控制**

运行于 Linux 的本地优先个人助手，通过 Brain 管道统一处理终端、语音与 Telegram 输入，持久记忆基于 ChromaDB 向量库与 SQLite 知识图谱。支持唤醒词、STT/TTS 全本地语音链路、APScheduler 夜间任务、桌面截图与 pyautogui 自动化、Gmail/日历/Classroom 集成。多智能体系统将任务委派给 researcher/developer/reviewer 子代理，所有本地推理经单一 LLM lane 串行化。默认本地运行，可配置远程端点；部分功能（Observer、主动干预）默认关闭，唤醒词依赖本地模型文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地优先：语音、记忆、推理全链路默认本地，默认不外发数据
- 多智能体委派：三个角色子代理各用小型本地模型，单一 lane 串行推理
- 端到端语音：Porcupine 唤醒词 + WebRTC VAD + faster-whisper STT + Piper TTS
- 桌面控制：截图 VLM 分析、坐标点击、pyautogui 自动化与无障碍树读取

## 适用场景

- 本地隐私环境下的个人语音助手
- 夜间自动处理邮件摘要与晨报生成
- 通过自然语言自动化桌面操作与多步工作流
- 多源网络研究与新闻汇总

## 场景标签

`AI 助手` `语音 Agent` `知识图谱` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Bantz is a local-first AI assistant that runs on your Linux machine and acts as a personal butler — it has a voice, 
> L30: - **LLM Lane** (`llm/lane.py`) — the single choke point for every agent/workflow/background LLM call: one local inf

## 星数曲线

```mermaid
xychart-beta
    title "miclaldogan/bantzv2 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-22"]
    y-axis "stars" 18 --> 21
    line [20, 19, 19]
```

2026-11-23 20 → 2026-12-22 19（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `8cfc7df9654c` · [字段定义](../../DATASET.md)*
