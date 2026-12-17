# zjmdong/studypal

⭐ 83 · Rust · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/zjmdong/studypal) · 个人维护 · 中文 README

**看纸面指尖指向的多模态 AI 学习辅导应用**

StudyPal 是面向学生作业辅导的桌面应用：摄像头检测纸面并展平透视，追踪指尖停留 1.5 秒定位具体步骤，配合离线唤醒词语音提问，由配置的模型服务生成针对该步骤的口头提示而非完整答案。视觉（YOLO+OpenCV）与语音唤醒/断句检测在本地离线运行，聊天/ASR/TTS 端点可配置。仅提供 Windows x64 与 macOS Apple Silicon 安装包，需自带 API key；未签名安装包需手动放行 SmartScreen。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 指尖停留 1.5 秒定位纸面步骤并语音提问
- 唤醒词与语音端点检测离线运行于本地
- 答案以 KaTeX 渲染并按教学口吻朗读公式
- 可配置任意 OpenAI 兼容 chat/转写/语音端点（含 localhost）

## 适用场景

- 写作业卡在某一步时指着纸面语音求提示
- 没有摄像头时上传题目照片或 PDF 以文字提问
- 中英双语界面下练习数学题的逐步辅导

## 场景标签

`语音 Agent` `多模态` `目标检测` · 领域:对话与助手

## 证据(README 行号)

> L5: A nonintrusive multi-modal AI tutor that looks at the paper you are working on.
> L68: Capture and inference run in a separate native process of the same Rust binary, so a camera or driver hiccup never 
> L120: - [x] Configurable chat / ASR / TTS endpoints, with presets for DeepSeek, Zhipu, SiliconFlow, Bailian and Doubao s

## 星数曲线

```mermaid
xychart-beta
    title "zjmdong/studypal 星数(近 9 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 19 --> 88
    line [24, 37, 57, 60, 65, 70, 79, 83, 83]
```

2026-12-07 24 → 2026-12-17 83（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `ec1220ec87ea` · [字段定义](../../DATASET.md)*
