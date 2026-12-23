# inikolax/remiqora-video

⭐ 25 · Python · GPL-3.0 · 推送 2026-11-25 · [GitHub](https://github.com/inikolax/remiqora-video) · [官网](https://remiqora.com/video/) · 个人维护 · 中文 README

**本地 AI 视频工作室：一句想法由本地 LLM 写分镜并逐场景生成成片**

Windows + NVIDIA 平台上的本地视频生成应用：本地语言模型（llama.cpp 运行 GGUF）将想法拆为分镜，再由 MiniMax H3、LTX 2.5/2.3 或 WAN 2.2 等视频模型逐场景拍摄并配声，应用负责拼接成片。内置蒙太奇时间线、节点图、卡点 MV、角色库与系列剧本；场景缓存避免重复生成，每个场景后有黑帧/冻结/跳变检查并自动重拍；输出支持 1080p/4K（RTX Video）、HDR10、48 fps（RIFE），可导出 DaVinci Resolve。模型权重从 Hugging Face 下载，官方声明仍在开发中、非稳定版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 LLM 按目标视频模型的 prompt 格式生成并维护分镜，角色描述逐场景保持一致
- MiniMax H3 / LTX 2.5 / 2.3 / WAN 2.2 / Krea 2 / FLUX.2 Klein 在单进程中按角色运行，切换即卸载旧模型
- 场景级缓存与生成后质检（黑帧/冻结/跳变/脸部漂移），异常自动换种子重拍一次
- 蒙太奇时间线、节点图（22 模板）、卡点 MV、1080p/4K/HDR10/48 fps 输出与 FCPXML 导出

## 适用场景

- 从一段想法描述直接生成 15 秒到 10 分钟的短片
- 为歌曲生成卡点 MV 与竖版短视频
- 在节点图中用分支尝试不同结局或不同剪辑版本
- 生成后导出到 DaVinci Resolve 继续剪辑调色

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L8:  A local, GPU-powered video studio. You describe an idea in a couple of sentences, and a local language model writes
> L39: - **A writer instead of a blank page.** A local language model (llama.cpp) splits your idea into scenes in the chos
> L41: - **One worker for every model.** H3, LTX, WAN, Krea 2 and FLUX.2 Klein all run in one process: ComfyUI's core used

## 星数曲线

```mermaid
xychart-beta
    title "inikolax/remiqora-video 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 16 --> 26
    line [17, 18, 20, 21, 22, 23, 24, 25, 25]
```

2026-11-24 17 → 2026-12-23 25（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e9c64b8bdd91` · [字段定义](../../DATASET.md)*
