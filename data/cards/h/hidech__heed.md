# hidech/heed

⭐ 21 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/hidech/heed) · 个人维护

**macOS 本地会议转写与说话人分离工具，附本地 AI 笔记**

面向 Apple Silicon Mac 的本地会议工具：录制时流式转写，停止后整段重转写并按声纹聚类区分说话人；支持跨会议声纹记忆、麦克风与系统音频双通道分离、本地模板化 AI 笔记与智能标题。语音识别走 Parakeet TDT v3（Apple Neural Engine），Linux 路径实验性，用 faster-whisper 与 pyannote。全部处理在本机完成，无需账号与 API key，安装通过 npx create-heed 或源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时转写 + 停止后带时间戳的整段精转写，声纹聚类区分说话人
- 跨会议声纹记忆：重命名说话人后可在后续会议识别同一声音
- AI 笔记与智能标题通过本地 Ollama 生成，模板含 summary/1-on-1/standup 等
- Apple Silicon 上经 Neural Engine 运行 Parakeet TDT v3，Linux 回退 faster-whisper

## 适用场景

- 会议通话中实时查看转写并区分发言人
- 会后生成本地 AI 会议纪要与标题
- 隐私要求下全程离线记录与归档（#tags 组织）

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L25: - **Nothing leaves your machine.** Speech recognition, diarization, and AI notes all run locally. No account, no AP
> L5:  Local meeting transcription, speaker diarization, and AI notes for your Mac.
> L159: - **AI notes with templates**: summary, 1-on-1, standup, interview, brainstorm, customer call, or your own. They r

## 星数曲线

```mermaid
xychart-beta
    title "hidech/heed 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-26"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-17 21 → 2026-12-26 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7ad6be02551e` · [字段定义](../../DATASET.md)*
