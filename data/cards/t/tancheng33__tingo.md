# tancheng33/tingo

⭐ 75 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/tancheng33/tingo) · [官网](https://tancheng33.github.io/tingo/en.html) · 个人维护 · 中文 README

**Mac/Windows 开源 AI 会议纪要应用，本地转写不上传录音**

Tingo 录制 Zoom、Teams、腾讯会议、飞书等通话与麦克风音频，在本机完成转写与说话人分离，再由用户选择的 LLM 生成含主题、决议、待办与风险的结构化纪要。每个结论绑定录音时间戳可回听，因果分析生成鱼骨图并标注无证据分支。录音不上传，可用 Ollama 离线生成纪要；桌面安装包约 13 MB，语音模型首次启动另行下载，无需 Python 或 ffmpeg。提供中英双语界面与 PDF/Word/SRT/Obsidian 等导出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地转写与说话人分离，录音不上传；Ollama 离线生成纪要
- 纪要每条内容带时间戳可跳转回听，鱼骨图分支绑定原文引述并标记无证据
- 支持 7 种可切换本地语音模型，中英混合及日韩粤转写
- 实时滚动纪要、跨会议全文搜索、语音记忆自动匹配说话人

## 适用场景

- 会议录音后快速生成带待办与负责人的纪要
- 本地处理敏感会议音频，不希望内容上传云端
- 中文会议录音转文字并区分说话人
- 把会议纪要导出到 Obsidian 或分享到飞书/钉钉群

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L26: Tingo records the audio of Zoom, Teams, Google Meet, Tencent Meeting or Feishu calls together with your microphone,
> L30: - **Your audio stays on your computer.** Transcription and speaker diarization run locally. A cloud model receives 
> L36: Looking for a **free, open-source, local alternative to Otter.ai, Granola, Fireflies.ai or Fathom**, an AI meeting 

## 星数曲线

```mermaid
xychart-beta
    title "tancheng33/tingo 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 49 --> 77
    line [51, 52, 53, 54, 55, 56, 57, 62, 65, 72, 75, 75]
```

2026-12-04 51 → 2027-01-02 75（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `8d2675c68959` · [字段定义](../../DATASET.md)*
