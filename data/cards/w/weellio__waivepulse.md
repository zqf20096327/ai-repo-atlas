# weellio/waivepulse

⭐ 28 · JavaScript · NOASSERTION · 推送 2026-11-18 · [GitHub](https://github.com/weellio/waivepulse) · [官网](http://waivepulse.com) · 个人维护

**本地离线 AI 音乐工作室：歌词+风格标签生成完整人声歌曲并可混音**

在本地 GPU 上运行的浏览器端 AI 音乐工作室，包含五个互联页面：通过 Ollama 本地运行 Llama 3.1 生成歌词，HeartMuLa 3B 模型按标签生成带人声的 MP3 歌曲，浏览器 DAW 将歌曲用 Demucs 分离为六轨并配 per-track EQ 与母带链，卡拉OK模式同步歌词并可录制 MP4 歌词视频，另内置 loop station 循环录音。要求 Windows 10/11 或 Linux 及 NVIDIA CUDA 显卡，macOS 不支持；无云端、无订阅、无 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HeartMuLa 3B 本地生成带人声完整歌曲，输出 MP3 并嵌入 ID3 元数据与封面
- Demucs 六轨分离 + 浏览器 DAW：7 段参数 EQ、母带链、侧链 ducking、MIDI 导出
- Ollama 本地 Llama 3.1 流式生成歌词，含音节统计与押韵查找（离线 CMU 词典）
- 卡拉OK页录制歌词视频为 1080p MP4；可选 ACE-Step 重写选区段落

## 适用场景

- 写歌词并用本地 GPU 生成带人声的完整歌曲
- 在浏览器 DAW 中对生成歌曲做分轨混音与母带处理
- 为歌曲录制同步歌词的卡拉OK视频
- 完全离线环境下的音乐创作与循环演奏

## 场景标签

 · 领域:音乐创作/音频生产

## 证据(README 行号)

> L7: Write a song. Generate it. Mix it. Perform it. On your own GPU.
> L9: WAIvePulse is a local AI music studio that runs five connected tools in one browser. You write lyrics (or have Llama
> L19: > **Platform:** Windows 10/11 or Linux. macOS has no NVIDIA CUDA support, so HeartMuLa cannot run there.

## 星数曲线

```mermaid
xychart-beta
    title "weellio/waivepulse 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-21", "2026-12-25"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-26 27 → 2026-12-25 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `c47f1c4ee737` · [字段定义](../../DATASET.md)*
