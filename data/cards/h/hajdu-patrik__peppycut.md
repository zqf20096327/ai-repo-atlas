# hajdu-patrik/peppycut

⭐ 125 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/hajdu-patrik/peppycut) · [官网](https://peppycut.vercel.app) · 个人维护

**本地 AI 视频切片工具：长视频自动产出 9:16 竖屏带字幕短片**

Peppycut 是在本机运行的开源 AI 视频切片工具，输入长视频、播客与直播录像，输出面向 TikTok、YouTube Shorts 与 Instagram Reels 的带字幕 9:16 短片。流程：Demucs 人声分离、Whisper 转录与词级对齐、本地 LLM（Qwen3-14B via Ollama）评分选段、镜头/人脸/说话人跟踪虚拟摄像机、ASS 动态字幕、响度规范。提供聊天应用与 CLI 两种入口，支持局域网手机配对与反向代理服务器部署，可切换 Ollama/OpenRouter/Claude 等 AI 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 LLM 选段：Qwen3-14B 全局对比重排，选不出重复片段
- 完整本地流水线：人声分离、转录对齐、人脸跟踪、词级字幕、−14 LUFS 响度
- 聊天式编辑：自然语言修改已生成切片并保留历史版本
- CLI 与 Web 双入口，支持局域网配对与 HTTPS 反向代理服务器模式

## 适用场景

- 把播客和直播录像批量切成短视频发布
- 本地处理视频，不经云端上传
- 为剪辑代营客户按 brief 运行切片活动并统计播放量
- 用聊天指令微调已生成短片的开场文字与配乐

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L21: **Peppycut** is a free, open-source AI video clipper that runs on your own computer. It turns long videos and strea
> L25: * **picks the moments with the strongest hooks** with a local LLM (Qwen3-14B through Ollama), ranked against each o
> L106: video ─► Demucs voice isolation ─► Whisper large-v3-turbo, the clips again with large-v3 (hotwords, the video's ow

## 星数曲线

```mermaid
xychart-beta
    title "hajdu-patrik/peppycut 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 120 --> 126
    line [121, 125]
```

2026-12-28 121 → 2026-12-30 125（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `e6a083319f62` · [字段定义](../../DATASET.md)*
