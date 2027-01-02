# begin0808/LiveCaption

⭐ 113 · JavaScript · 推送 2026-12-13 · [GitHub](https://github.com/begin0808/LiveCaption) · 个人维护 · 中文 README

**网页影音实时双语字幕：本地语音识别加可选离线翻译**

由 Chrome 扩展与 Python 后端组成的实时字幕系统：通过 tabCapture 捕获分页音频，经 Silero VAD 流式断句后交由本机 SenseVoice-Small（Sherpa-ONNX）识别中/英/日/韩/粤语，字幕以双语悬浮窗显示。翻译引擎按 DeepSeek→Ollama→Google Translate 顺序取首个可用者；语音识别 100% 本机执行，配合 Ollama 与「严格离线模式」可完全离线。支持逐字稿 Markdown 自动存档，另提供 Windows 一键运行发布包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分页音频独占捕获，不占用麦克风且不收环境噪音
- Silero VAD 即时断句 + SenseVoice 本机识别，约 1-2 秒显示字幕
- 翻译引擎热插拔：Ollama（Qwen 2.5 3B）/ DeepSeek API / 免费 Google Translate 备援
- 严格离线模式下语音识别与翻译均不离机

## 适用场景

- 看 YouTube 外语视频时生成双语字幕辅助理解
- 线上课程与视讯会议的实时字幕记录
- 为听障人士提供网页影音字幕辅助
- 无网络或注重隐私环境下离线观看直播字幕

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L11: Studio0808 LiveCaption 是一套專為瀏覽器影片設計的即時語音識別與雙語字幕翻譯系統。語音辨識 100% 在您的本機電腦執行，翻譯可依需求選擇全離線本機模型（Ollama）或雲端引擎（DeepSeek／Googl
> L26:  - 後端利用高效的 **Silero VAD (語音活動檢測)** 進行即時流式監聽與斷句（預設當說話停頓達 0.5 秒時自動切分句子），並在句子結束的瞬間交給 **SenseVoice-Small** 大模型進行高速本機解碼。
> L29:  - 語音辨識 100% 由本機 **Sherpa-ONNX** 處理，音訊永不上傳。

## 星数曲线

```mermaid
xychart-beta
    title "begin0808/LiveCaption 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-16", "2026-12-18", "2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 105 --> 115
    line [106, 107, 108, 110, 113, 114, 113, 113]
```

2026-12-03 106 → 2027-01-02 113（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7397ff7ce23a` · [字段定义](../../DATASET.md)*
