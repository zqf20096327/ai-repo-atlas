# khangbuiquoc203/vicecut

⭐ 17 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/khangbuiquoc203/vicecut) · [官网](https://github.com/khangbuiquoc203/vicecut#readme) · 个人维护

**自托管工具：AI 从越南语 GTA VI 直播中剪出带字幕的短视频**

ViceCut 是一个自托管的开源流水线：跟踪用户关注的越南语 GTA VI 频道的直播回放与投稿，通过弹幕爆发、评论时间戳、Most replayed 曲线、响度与语音转写等多信号定位精彩片段，由 Whisper 转写、本地 LLM（Ollama）裁剪打分并撰写越南语标题与标签，渲染成 9:16 竖版片段后进入网页 Studio 供人工审核，默认以 dry-run 模式写文件，TikTok 发布功能为实验性且默认关闭。支持 Docker、pipx、源码安装，模型下载由内置设置向导完成。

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

- 多信号精彩时刻检测：弹幕基线爆发、评论时间戳、Most replayed 曲线、响度与本地 AI 语音分析
- 本地流水线：Whisper 转写 + Ollama LLM 裁剪打分写钩子 + 视觉模型校验画面
- 9:16 渲染：词级越南语字幕、webcam 面板布局、−14 LUFS、GPU 可用时启用 NVENC
- 网页 Studio 审核：键盘快捷键、命令面板、任务进度与系统健康检查

## 适用场景

- 把关注的越南语 GTA 直播回放自动剪成待审核的短视频片段
- 全程本地运行 AI 模型、不经外部服务处理视频内容
- 以 dry-run 模式离线生成片段与文案再人工决定是否发布

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L23: ViceCut watches the Vietnamese GTA 6 (GTA VI) scene for you. It finds the moments worth sharing in the
> L56: - 🧠 **AI picks, trims and writes:** Whisper transcribes, a local LLM (Ollama) trims each clip to the moment,
> L61: - ✅ **You stay in control:** every clip waits for your review (keyboard shortcuts, undo, "next clip"), you

## 星数曲线

```mermaid
xychart-beta
    title "khangbuiquoc203/vicecut 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-12"]
    y-axis "stars" 10 --> 18
    line [11, 14, 16, 17, 17]
```

2026-12-04 11 → 2026-12-12 17（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `62b511978992` · [字段定义](../../DATASET.md)*
