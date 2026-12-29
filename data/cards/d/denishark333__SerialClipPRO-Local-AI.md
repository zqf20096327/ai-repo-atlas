# denishark333/SerialClipPRO-Local-AI

⭐ 123 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/denishark333/SerialClipPRO-Local-AI) · [官网](https://www.serialclip.pro/) · 个人维护

**本地 AI 自动把长 VOD 切成竖版字幕短视频，供主播发布**

面向主播/内容创作者的 Windows 桌面应用（FastAPI + React），读取 Twitch、YouTube、Kick 的 VOD 或本地视频，用 AI 找出亮点并渲染成 9:16 竖版剪辑，带动画字幕、AI 建议标题与发布文案。默认全部本地运行：选片用 Ollama，转录用 Whisper，渲染支持 NVIDIA/AMD/Intel 或 CPU；也可改用自有 API key（Gemini 等）、ChatGPT 账号或任意 OpenAI 兼容地址。提供播客人脸追踪取景、视频队列、手机浏览器远程操作。需 Windows 10/11 64 位，无显卡时处理明显变慢。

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

- 本地选片（Ollama）与本地转录（Whisper），语音文本不出本机
- 渲染支持 NVENC、AMD/AMF、QuickSync 或 CPU
- 播客模式按人脸切换特写/分屏，Webcam 框可自动重找
- My segments 模式无 AI，可跨最多 5 个视频拼接片段

## 适用场景

- 直播 VOD 太长没时间剪，让 AI 自动出候选竖版剪辑
- 播客录像按说话人自动分屏/特写转竖版
- 无外网账号订阅依赖，在本地批量跑剪辑队列

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L18: Serial ClipPRO: local AI finds the best moments of your VODs and turns them into vertical clips with subtitles
> L22: Long streams and no time to edit? Serial ClipPRO analyzes your VODs and prepares vertical clips while you are away 
> L53: |**Local AI** (default)|Runs on your PC with Ollama. The speech text does not leave it.|

## 星数曲线

```mermaid
xychart-beta
    title "denishark333/SerialClipPRO-Local-AI 星数(近 6 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-29"]
    y-axis "stars" 112 --> 124
    line [113, 115, 117, 121, 123, 123]
```

2026-12-23 113 → 2026-12-29 123（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `cab5564d82af` · [字段定义](../../DATASET.md)*
