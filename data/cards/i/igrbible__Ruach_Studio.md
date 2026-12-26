# igrbible/Ruach_Studio

⭐ 179 · C++ · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/igrbible/Ruach_Studio) · [官网](https://ruachstudio.art) · 组织维护

**本地运行的 AI 音乐生成工作站：作词作曲演唱渲染全流程**

围绕开源歌曲模型 YuE2（含自研 YuE2-RS-FTW-4.6B v2）构建的本地音乐生成套件，在自有 NVIDIA GPU 上运行。包含八个功能间：Musician 作曲演唱（先输出 ABC 乐谱可编辑）、Writer 歌词、Refiner 后期（30+ 节点与 DAW）、Artist 封面（Qwen-Image）、Videographer 音乐视频、Narrator 语音朗读、Librarian 作品管理、LoRA Trainer 自有歌曲训练。需自备 Linux 机器与 NVIDIA GPU（24 GB，小模型 16 GB），不支持免费云 GPU，安装占 30+ GB 磁盘，并在机器上编译 C++/CUDA 引擎。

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

- YuE2 模型本地生成完整歌曲，先写 ABC 乐谱再渲染，可在 piano roll 编辑
- Refiner 含 30+ 后期节点与 DAW（EQ、压缩、自动化），可导出 REAPER 工程
- Narrator 基于 Fish Audio Drama 3 十二语言朗读，支持声音克隆（需授权）
- 提供 OpenAPI 3.1 API 与 MCP server，支持多 GPU 分工与 LoRA 训练

## 适用场景

- 在自己的 GPU 上从歌词与风格描述生成整首歌
- 用 AI 生成乐谱后手动编辑旋律与和弦再渲染
- 用自己的歌曲训练 LoRA 适配器补足模型不会演奏的乐器
- 为歌曲生成封面图与节拍对齐的音乐视频

## 场景标签

`图像生成` `微调` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Ruach Studio — a free, open-source, local AI music generator (an open alternative to SUNO), powered by YuE2-RS-FTW
> L17: **Songs from words, on your own machine.** A full studio around **YuE2**, the open song model: write the style and 
> L13: > **⚠ Not on free cloud GPUs.** Ruach Studio does not run on Google Colab, Kaggle or any free notebook GPU, so don'

## 星数曲线

```mermaid
xychart-beta
    title "igrbible/Ruach_Studio 星数(近 19 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 106 --> 185
    line [112, 122, 125, 128, 135, 141, 144, 146, 149, 152, 155, 157, 158, 169, 173, 174, 175, 178, 179]
```

2026-12-05 112 → 2026-12-26 179（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `7f83b365232c` · [字段定义](../../DATASET.md)*
