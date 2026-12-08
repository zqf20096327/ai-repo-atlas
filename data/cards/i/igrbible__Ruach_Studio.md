# igrbible/Ruach_Studio

⭐ 125 · C++ · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/igrbible/Ruach_Studio) · [官网](https://ruachstudio.art) · 组织维护

**本地运行的 AI 音乐生成工作站，从歌词与风格生成完整歌曲**

围绕开源歌曲模型 YuE2 构建的本地音乐工作站，在自有 NVIDIA GPU 上完成写词、作曲、演唱与渲染，歌曲最高约八分钟。包含八个功能房间：Musician 作曲、Writer 用聊天模型写词、Refiner 提供三十多个节点（人声分离、去噪、响度母带、音转 MIDI）与 DAW、Artist 生成封面、Videographer 生成 MV、Narrator 语音朗读、Librarian 管理每次成品、LoRA Trainer 用自己的歌曲训练模型。乐谱以 ABC 先行生成并可在钢琴卷帘中编辑。需 Linux（Windows 11 与 Apple Silicon Mac 为 beta）、24 GB 显存跑全部功能，不支持 Colab/Kaggle 免费云 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- YuE2 先生成 ABC 乐谱再渲染，支持钢琴卷帘编辑与导入 MIDI
- 30+ 节点的 Refiner 画布与内置 DAW（EQ、压缩、自动化）
- 用自己的歌曲在站内做 bf16 LoRA 训练，支持多卡
- OpenAPI 3.1 API 与 MCP server，可接 Claude Code/Claude Desktop

## 适用场景

- 在本地 GPU 上从风格和歌词生成完整歌曲
- 用自己的歌曲训练 LoRA 定制模型音色
- 生成 stems 后导入 REAPER 等外部 DAW 继续混音
- 为歌曲生成封面图和 MV

## 场景标签

`图像生成` `微调` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Ruach Studio — a free, open-source, local AI music generator (an open alternative to SUNO), powered by YuE2-RS-FTW
> L17: **Songs from words, on your own machine.** A full studio around **YuE2**, the open song model: write the style and 
> L13: > **⚠ Not on free cloud GPUs.** Ruach Studio does not run on Google Colab, Kaggle or any free notebook GPU, so don'

## 星数曲线

```mermaid
xychart-beta
    title "igrbible/Ruach_Studio 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 111 --> 126
    line [112, 122, 125, 125]
```

2026-12-05 112 → 2026-12-08 125（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `0d1edb1f7324` · [字段定义](../../DATASET.md)*
