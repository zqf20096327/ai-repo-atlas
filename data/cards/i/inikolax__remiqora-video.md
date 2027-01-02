# inikolax/remiqora-video

⭐ 25 · Python · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/inikolax/remiqora-video) · [官网](https://remiqora.com/video/) · 个人维护 · 中文 README

**本地 AI 视频工作室：一句话创意经本地 LLM 分镜后逐场景生成成片**

面向 Windows + NVIDIA 的本地视频生成应用：本地语言模型（llama.cpp）将创意拆写成分镜脚本，MiniMax H3、LTX 2.5/2.3 或 WAN 2.2 5B 逐场景生成带声音的视频，应用负责串联组装。提供蒙太奇时间线、演员与道具库、节点画布（19 个预置图）、按节拍剪辑的音乐视频，输出支持 1080p/4K（RTX Video）/HDR10/48fps（RIFE），可导出 DaVinci Resolve 时间线。场景结果按键缓存，仅重拍被编辑的场景；支持可选的云端 GPU 运行模型。项目自述仍在积极开发中，非稳定版本。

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

- 本地 LLM 按所选视频模型的 prompt 格式生成分镜，支持逐场景编辑与续写
- H3/LTX/WAN 等模型经 ComfyUI 核心以库形式在同一进程运行，无 ComfyUI 服务器
- 场景按键缓存，换音乐/剪辑/输出格式只需数秒，仅重拍受影响场景
- 每场景自动检查黑帧、冻结、跳变等问题并以新 seed 重拍一次

## 适用场景

- 从一句创意生成一分钟以上的连贯短片
- 为歌曲生成按节拍剪辑的竖屏音乐视频
- 在本地离线管理视频项目的演员、道具与多版本分支
- 导出时间线到 DaVinci Resolve 继续后期

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L8:  A local, GPU-powered video studio. You describe an idea in a couple of sentences, and a local language model writes
> L40: - **A writer instead of a blank page.** A local language model (llama.cpp) splits your idea into scenes in the chos
> L42: - **One worker for every model.** H3, LTX, WAN, Krea 2, MOSS Image and FLUX.2 / FLUX.3 Klein all run in one process

## 星数曲线

```mermaid
xychart-beta
    title "inikolax/remiqora-video 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-16", "2026-12-20", "2026-12-22", "2027-01-02"]
    y-axis "stars" 20 --> 26
    line [21, 22, 23, 24, 25, 25]
```

2026-12-03 21 → 2027-01-02 25（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ffd893fce9d4` · [字段定义](../../DATASET.md)*
