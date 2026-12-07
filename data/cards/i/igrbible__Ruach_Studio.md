# igrbible/Ruach_Studio

⭐ 125 · C++ · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/igrbible/Ruach_Studio) · [官网](https://ruachstudio.art) · 组织维护

**本地开源 AI 音乐生成工作站：写词作曲演唱一条龙**

围绕开源歌曲模型 YuE2 构建的本地音乐生成工作站，在用户自己的 NVIDIA GPU 上由风格与歌词生成最长八分钟的完整歌曲（人声演唱）。先以 ABC 输出可编辑乐谱再渲染音频，支持钢琴卷帘编辑、MIDI 导入、片段替换与双种子复现。附带 Refiner（30+ 节点：分轨、去噪、响度、DAW）、Qwen-Image 封面生成、MiniMax H3 音乐视频、Fish Audio Drama 3 十二语言旁白、自有歌曲 LoRA 训练、作品库管理与 C2PA 签名。需 24 GB 显卡与 Linux（Windows/Mac beta），磁盘占用约 23–69 GB，数据不离开本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 YuE2 在本地 GPU 生成最长八分钟的完整歌曲，先出 ABC 乐谱可编辑
- 八个功能房间：作曲、写词、精修、封面、视频、旁白、作品库、LoRA 训练
- 30+ 节点的 Refiner 画布与带 EQ/压缩/自动化的内置 DAW
- OpenAPI 3.1 API 与 MCP 服务器，可在 REAPER 中导出带乐谱与歌词的工程

## 适用场景

- 用自己的显卡离线生成带人声的完整歌曲
- 对自己录制的乐器或歌声训练 LoRA 适配模型
- 生成封面与节拍对齐的音乐视频
- 导出分轨到 REAPER/DAW 继续混音

## 场景标签

`图像生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L3: **Ruach Studio — a free, open-source, local AI music generator (an open alternative to SUNO), powered by YuE2-RS-FTW
> L17: **Songs from words, on your own machine.** A full studio around **YuE2**, the open song model: write the style and 
> L22: > - **Eight rooms on one page**: the Musician makes the song, the Writer writes it, the Refiner finishes it, the Ar

## 星数曲线

```mermaid
xychart-beta
    title "igrbible/Ruach_Studio 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 111 --> 126
    line [112, 122, 125]
```

2026-12-05 112 → 2026-12-07 125（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `525e5e90165a` · [字段定义](../../DATASET.md)*
