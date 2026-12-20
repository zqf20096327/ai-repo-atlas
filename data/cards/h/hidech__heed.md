# hidech/heed

⭐ 21 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/hidech/heed) · 个人维护

**macOS 本地会议转录、说话人分离与 AI 笔记工具**

面向 Mac（Apple Silicon）用户的本地会议记录工具：录制时实时生成转录文本，停止后再以完整准确度重新转录并生成带时间戳的最终稿；通过声纹嵌入聚类区分说话人，支持跨会议的声纹记忆（重命名一次即可识别同一人）。AI 笔记与智能标题通过本地 Ollama 生成，提供 summary、standup、interview 等模板。语音识别（Parakeet TDT v3）经 FluidAudio 运行在 Apple Neural Engine 上，无 API key、无上传。Linux 路径为实验性且有已知安装缺口，Windows 不支持。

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

- 实时转录 + 停止后高精度重转录，全部本地运行，无账号与上传
- 声纹聚类说话人分离与跨会议 voice memory
- AI 笔记模板经本地 Ollama 运行，支持自定义模板与 #tags 组织
- 内置硬件基准测速与运行时降级机制（跟不上时切换更轻模型）

## 适用场景

- 会上实时查看各说话人的转录文本
- 会后自动生成会议纪要、一对一或站会笔记
- 远程会议中捕获 Zoom/Meet/Teams 等通话音频并按声色区分发言人

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Local meeting transcription, speaker diarization, and AI notes for your Mac.
> L25: - **Nothing leaves your machine.** Speech recognition, diarization, and AI notes all run locally. No account, no AP
> L105: - **AI notes with templates**: summary, 1-on-1, standup, interview, brainstorm, customer call, or your own. They r

## 星数曲线

```mermaid
xychart-beta
    title "hidech/heed 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-20"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-17 21 → 2026-12-20 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ea20434f3728` · [字段定义](../../DATASET.md)*
