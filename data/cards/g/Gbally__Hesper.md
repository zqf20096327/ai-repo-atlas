# Gbally/Hesper

⭐ 33 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Gbally/Hesper) · [官网](https://gbally.github.io/Hesper/) · 个人维护

**面向 Teams/Zoom/Meet 用户的离线本地 AI 会议记录应用**

在 macOS/Windows/Linux 上运行的会议记录工具：录制通话的麦克风与会议音频为双音轨，用 Whisper 做语音识别、sherpa-onnx 做说话人分离，再用 Qwen3（MLX）生成摘要、决策与带真实日期的待办，全部在本地设备运行，无账号、无云端传输。支持说话人命名记忆、多语言切换检测、术语词表、日历关联、笔记导出（Markdown/Obsidian）与本地问答（带出处）。待办与决策会对照转录复核两次。应用未公证/未签名时需手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Whisper + 说话人分离 + Qwen3 全本地流水线，100% 离线运行
- 每个待办可回溯到对应转录行并播放该时刻音频
- 语音指纹本地保存，命名一次后后续会议自动识别说话人
- 支持导入 .vtt/.srt/.docx 等外部转录生成同样结构的笔记

## 适用场景

- Teams/Zoom/Meet 通话后自动生成摘要、决策与待办清单
- 在不上传录音的前提下归档与检索会议内容
- 用本地 AI 向自己的全部会议笔记提问并获取出处

## 场景标签

`知识库管理` `语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L26: Meeting assistants usually send your calls to a cloud service. Hesper doesn't: speech
> L156: Meeting audio (ScreenCaptureKit) ─┐                 ┌─ Whisper large-v3-turbo (MLX, GPU)
> L168: The app is a SwiftUI menu bar app (`mac/`); the processing is a Python engine (`src/hesper/`)

## 星数曲线

```mermaid
xychart-beta
    title "Gbally/Hesper 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 19
    line [5, 17, 18, 18]
```

2026-11-26 5 → 2027-01-02 18（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `df9ac8b19f9a` · [字段定义](../../DATASET.md)*
