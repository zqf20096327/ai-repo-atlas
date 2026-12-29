# igrbible/Ruach_Studio

⭐ 183 · C++ · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/igrbible/Ruach_Studio) · [官网](https://ruachstudio.art) · 组织维护 · 中文 README

**本地运行的 AI 音乐生成工作站，作词即可成歌**

围绕 YuE2 开放歌曲模型（自研微调 YuE2-RS-FTW-4.6B）的本地音乐工作站：写风格与歌词后在自有 GPU 上作曲、演唱并渲染整首歌，最长八分钟。含八个功能房间：Musician 生成、Writer 写词、Refiner（30+ 节点画布与 DAW）、封面/视频生成、十二语种旁白、素材库与 LoRA 训练。生成先产出可编辑的 ABC 乐谱再合成。需 NVIDIA 显卡（6/8/24 GB 分档），安装后在机器上编译 C++/CUDA 引擎并下载约 13 GB 模型，不支持免费云 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整首歌生成，先输出可编辑的 ABC 乐谱与钢琴卷帘
- 八个房间：作曲、写词、精修、封面、视频、旁白、曲库、LoRA 训练
- 提供 OpenAPI 与 MCP 服务器接入脚本与 agent
- 十四种界面语言，含中/俄/乌等

## 适用场景

- 在自己显卡上无需订阅生成整首歌曲
- 用 LoRA 让模型学会自己的歌曲风格
- 生成歌曲封面与 16:9/9:16 音乐视频
- 把生成的 stems 与乐谱导出到 REAPER 等音频制作软件（DAW）继续编辑

## 场景标签

`图像生成` `视频生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L5: **A free, open-source, local AI music generator (an open alternative to SUNO): write the words and a style, and the 
> L40: > - **Eight rooms on one page**: the Musician makes the song, the Writer writes it, the Refiner finishes it, the Ar
> L31: > **⚠ Not on free cloud GPUs.** Ruach Studio does not run on Google Colab, Kaggle or any free notebook GPU, so don'

## 星数曲线

```mermaid
xychart-beta
    title "igrbible/Ruach_Studio 星数(近 22 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 105 --> 190
    line [112, 122, 125, 128, 135, 141, 144, 146, 149, 152, 155, 157, 158, 169, 173, 174, 175, 178, 179, 181, 183, 183]
```

2026-12-05 112 → 2026-12-29 183（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `3bf450d2ce1a` · [字段定义](../../DATASET.md)*
