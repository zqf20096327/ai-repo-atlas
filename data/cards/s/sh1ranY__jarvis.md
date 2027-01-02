# sh1ranY/jarvis

⭐ 4 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/sh1ranY/jarvis) · 个人维护 · 中文 README

**从个人文件库回答问题的语音助手，带来源核验**

面向 Mac 的个人语音助手：以 Qwen3-Embedding 做标题/段落向量加精确词的三路混合检索，从约 1.8 万个个人文件中定位出处；用 LLM 维护带逐句引用校验的 wiki 页面回答'当前状态'类问题；语音链路（Silero VAD、Whisper small、Breeze TTS）全部本地运行；删除/发送等敏感操作经命令解析的 guard 拦截等待确认。完整安装私有，仓库公开浏览器演示（虚构数据）、测试与评测脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三路混合检索：标题向量、段落向量与精确词合并排名，两阶段量化搜索
- wiki 每句带引用且由程序核验日期/数字/姓名，页面逐行修订
- 本地语音引擎（MLX、Silero VAD、Whisper small、Breeze TTS 2），无按分钟计费
- shell 命令 guard 解析管道/子脚本，删除与发送前等待确认并备份到废纸篓

## 适用场景

- 用语音询问自己文件库里同事最近写了什么、项目进展
- 为课程/项目维护带引用来源的知识页面
- 让 agent 执行文件操作，删除和发送类动作需人工确认

## 场景标签

`语音 Agent` `文档问答` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L7: I talk to my Mac, and it answers from 18,902 of my own files. Ask what a colleague last wrote or where a project sta
> L33: |Archive|SQLite FTS5, QMD, Qwen3-Embedding 0.6B|Finds the right files by word and by meaning|
> L31: |Voice engine|Python, MLX, Silero VAD, Whisper small, Breeze TTS 2|Hears, transcribes and speaks on the Mac, with n

## 星数曲线

```mermaid
xychart-beta
    title "sh1ranY/jarvis 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-31 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `6df2ad333218` · [字段定义](../../DATASET.md)*
