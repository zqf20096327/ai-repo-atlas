# igrbible/Ruach_Studio

⭐ 193 · C++ · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/igrbible/Ruach_Studio) · [官网](https://ruachstudio.art) · 个人维护 · 中文 README

**本地运行的 AI 音乐生成工作站：写词与风格即整曲合成**

围绕开源歌曲模型 YuE2-RS-FTW-4.6B 构建的本地音乐工作站，在自有 GPU 上完成作曲、演唱与渲染，数据不离开本机。包含八个房间：写词、作曲（先出可编辑的 ABC 乐谱与钢琴卷帘）、Refiner 后期（30+ 节点与 DAW）、封面与 MV 生成、旁白朗读、作品管理与 LoRA 训练。提供 Windows/Linux/macOS 安装包，首次启动拉取 13 GB 模型，需要 6 GB 起步的 NVIDIA 显卡，安装占用 30 GB 以上磁盘，不支持免费云 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 八个房间覆盖写词、作曲、后期、封面、MV、旁白、管理与 LoRA 训练
- 先生成可编辑 ABC 乐谱与钢琴卷帘，可导入自有乐谱或 MIDI
- Refiner 提供 stem 分离、响度目标母带、音转 MIDI 与带 EQ/压缩的 DAW
- 提供 OpenAPI 接口与 MCP server，可接入 Claude Code 等客户端

## 适用场景

- 在本地显卡上从歌词与风格生成整首歌曲
- 先编辑乐谱再让模型续写或伴奏演唱
- 用自己的歌曲 LoRA 训练专属模型
- 生成封面与节拍剪辑的音乐视频

## 场景标签

`图像生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L5: **A free, open-source, local AI music generator (an open alternative to SUNO): write the words and a style, and the 
> L42: **Songs from words, on your own machine.** A full studio around **YuE2**, the open song model: write the style and 
> L47: > - **Eight rooms on one page**: the Musician makes the song, the Writer writes it, the Refiner finishes it, the Ar

## 星数曲线

```mermaid
xychart-beta
    title "igrbible/Ruach_Studio 星数(近 24 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 104 --> 201
    line [112, 122, 125, 128, 135, 141, 144, 146, 149, 152, 155, 157, 158, 169, 173, 174, 175, 178, 179, 181, 183, 191, 193, 193]
```

2026-12-05 112 → 2027-01-02 193（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `0af569ca8519` · [字段定义](../../DATASET.md)*
