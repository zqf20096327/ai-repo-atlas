# khangbuiquoc203/vicecut

⭐ 17 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/khangbuiquoc203/vicecut) · [官网](https://github.com/khangbuiquoc203/vicecut#readme) · 个人维护 · 中文 README

**自托管工具：把越南语 GTA VI 直播切片成带越南语字幕的 9:16 短视频**

自托管的开源流水线，扫描用户指定的越南语 GTA VI 频道直播回放与上传视频，通过聊天高能片段、评论区时间戳、Most Replayed 曲线与响度定位片段，仅下载相关区间；Whisper 转写、Ollama 模型精修剪切点、打分并生成越南语 hook/标题/标签，视觉模型核对画面，ffmpeg 渲染 9:16 逐词字幕竖版视频。所有剪辑先进入 Web Studio 人工审核，默认仅写文件不发布；本地运行模型，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Whisper 转写 + Ollama 模型完成剪切点精修、0-10 打分与越南语文案生成
- 多信号定位精彩片段：聊天爆发、越南语热词、评论时间戳、Most Replayed、响度
- Web Studio 键盘化审核流程（A 批准/R 拒绝/J-K-L 拖动），发布需人工批准
- 按内存/显存分档推荐 Whisper 与 qwen2.5 模型，NVENC 可用时启用

## 适用场景

- 批量把关注的越南语 GTA 直播回放剪成 TikTok 竖版短片
- 在本地跑模型生成带逐词越南语字幕的高光剪辑
- 先人工审核再决定哪些片段发布到 TikTok

## 场景标签

`AI 写作` `语音识别` `推理引擎` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L24: ViceCut watches the Vietnamese GTA 6 scene from your own machine. You pick the channels. It goes through their fini
> L46: - 🧠 **Trims and writes with local models.** Whisper transcribes. An Ollama model trims each clip to the moment, sco
> L118: |Your machine|Speech model|AI model (Ollama)|Notes|

## 星数曲线

```mermaid
xychart-beta
    title "khangbuiquoc203/vicecut 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2027-01-02"]
    y-axis "stars" 10 --> 18
    line [11, 14, 16, 17, 17]
```

2026-12-04 11 → 2027-01-02 17（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4896c04e04ba` · [字段定义](../../DATASET.md)*
