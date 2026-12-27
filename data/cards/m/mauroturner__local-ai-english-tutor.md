# mauroturner/local-ai-english-tutor

⭐ 4 · Python · 推送 2026-11-16 · [GitHub](https://github.com/mauroturner/local-ai-english-tutor) · 个人维护

**Windows 上完全离线的英语口语陪练与语法反馈应用**

面向英语学习者的本地桌面应用：按住按键说话，Whisper 转录语音，本地 LLM（经 Ollama）生成对话回复与延后的语法纠正，Piper 语音朗读回复。运行时不联网，唯一下载为首次运行的 Whisper 模型。提供会话报告、Anki 卡片导出、间隔重复练习、影子跟读/最小对/听写训练、西班牙语解释等。限制：仅 Windows 10/11，需 Python 3.11 与已安装运行的 Ollama；无 Piper 时仅文本模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Whisper 字面转录 + Ollama 本地对话，运行时无云服务
- 会话结束报告：错误列表（原句→纠正+原因）、词汇量与填充词统计
- 错误持久化列表配间隔重复（1/3/7/14/30 天）与针对性口语练习
- Anki 导出、Anki 卡片、影子跟读/最小对/听写逐词判分

## 适用场景

- 在没有网络或注重隐私的环境下练习英语口语
- 通过会话报告和错误列表追踪并针对性练习薄弱语法点
- 用间隔重复和练习模式巩固常犯错误
- 求职面试/餐厅/就医等场景角色扮演练习

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: Practise spoken English with a conversation partner that runs **fully offline** on your Windows PC.
> L5: You hold a key and talk. The app transcribes your speech with Whisper, sends it to a local language model (Ollama), 

## 星数曲线

```mermaid
xychart-beta
    title "mauroturner/local-ai-english-tutor 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2026-12-27 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `bf28f135599f` · [字段定义](../../DATASET.md)*
