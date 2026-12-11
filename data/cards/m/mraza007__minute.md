# mraza007/minute

⭐ 33 · Rust · MIT · 推送 2026-12-03 · [GitHub](https://github.com/mraza007/minute) · [官网](https://minutenotes.app) · 组织维护

**Mac 本地会议记录应用：录音、转录并生成会议纪要**

面向 Mac 用户的开源会议笔记应用，运行于本地：检测 Zoom/Teams 等会议应用后录音，用 Whisper 实时转录，由本地语言模型生成摘要、决定事项与行动项，并支持按语音区分说话人、全文检索、问答与导出 Markdown/Obsidian。每条笔记为磁盘上的普通文件，录音默认 30 天后自动删除。以 ZIP 安装包分发（Apple silicon 为已测试目标），MIT 许可，无账号与数据分析。Intel 构建未在实体硬件上测试，大 Whisper 模型需 Apple silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Whisper 本地实时转录 + 本地 LLM 生成摘要/决定/行动项
- 说话人识别与语音档案记忆（两个小模型共 34 MB）
- 每条笔记为普通文件（audio.wav/transcript.json 等），无网络参与处理
- Obsidian 集成与 Markdown 导出，可按型号内存标注适配模型

## 适用场景

- 会议中实时生成转录与纪要，不开麦给第三方机器人
- 断网环境下录制并总结会议
- 把会议笔记写入 Obsidian 知识库
- 对某次会议提问并跳转到对应录音时刻

## 场景标签

`语音识别` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L5: Minute records a meeting, transcribes it while you talk, and writes the summary.
> L6: All of it runs on your Mac.
> L159: Minute uses Whisper for transcription, a language model for summaries and Ask,

## 星数曲线

```mermaid
xychart-beta
    title "mraza007/minute 星数(近 8 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-27", "2026-12-04", "2026-12-11"]
    y-axis "stars" 20 --> 34
    line [21, 22, 28, 30, 31, 32, 33, 33]
```

2026-11-12 21 → 2026-12-11 33（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `0624ef6e81ab` · [字段定义](../../DATASET.md)*
