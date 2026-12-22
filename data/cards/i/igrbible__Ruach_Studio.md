# igrbible/Ruach_Studio

⭐ 173 · C++ · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/igrbible/Ruach_Studio) · [官网](https://ruachstudio.art) · 组织维护

**本地运行的 AI 音乐生成与制作工作台：从歌词到歌曲、封面、视频**

围绕 YuE2 开源歌曲模型构建的本地音乐工作站：八个功能房间覆盖写词（Writer）、作曲与演唱（Musician）、后期（Refiner 含约 30 个节点与 DAW）、封面（Artist）、MV（Videographer）、朗读（Narrator）、作品管理与 LoRA 训练。模型经 yue2.cpp 在本地 NVIDIA GPU 上运行，先以 ABC 记谱再合成，可编辑乐谱、分段改写、双种子复现。需自有 GPU（全功能 24 GB 显存）、Linux 与 30 GB 以上磁盘，不支持免费云端 GPU。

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

- 先写 ABC 乐谱再合成，支持 piano roll 编辑、导入 MIDI/自写和弦
- Refiner 含分轨、去嗡声、响度重制、声转 MIDI 与 DAW，可导出 REAPER 工程
- Narrator 基于 Drama 3 以 12 种语言朗读，支持语音克隆与重音词典
- 提供 OpenAPI 3.1 接口与 MCP 服务器（Claude Code/Claude Desktop）

## 适用场景

- 在我自己的 GPU 上写歌词并生成完整歌曲
- 给生成的歌曲做分轨、修嗡声、响度母带并导出到 DAW
- 用自己的歌曲训练 LoRA 适配器定制唱法
- 从文字生成封面图和配乐 MV

## 场景标签

`图像生成` `语音合成` `微调` · 领域:内容生成

## 证据(README 行号)

> L17: **Songs from words, on your own machine.** A full studio around **YuE2**, the open song model: write the style and 
> L22: > - **Eight rooms on one page**: the Musician makes the song, the Writer writes it, the Refiner finishes it, the Ar
> L65: > | **what you need** | **an NVIDIA GPU (24 GB for everything at full precision), Linux (Windows 11 and a Mac with 

## 星数曲线

```mermaid
xychart-beta
    title "igrbible/Ruach_Studio 星数(近 15 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 106 --> 179
    line [112, 122, 125, 128, 135, 141, 144, 146, 149, 152, 155, 157, 158, 169, 173]
```

2026-12-05 112 → 2026-12-22 173（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `844643abc587` · [字段定义](../../DATASET.md)*
