# igrbible/Ruach_Studio

⭐ 178 · C++ · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/igrbible/Ruach_Studio) · [官网](https://ruachstudio.art) · 个人维护

**本地运行的 AI 音乐生成工作站：作词作曲演唱渲染一站式**

围绕开源歌曲模型 YuE2（含自研微调 YuE2-RS-FTW-4.6B）构建的本地音乐生成套件，在自有 NVIDIA GPU 上从风格与歌词生成完整歌曲（最长八分钟），并先输出可编辑的 ABC 乐谱。八个功能间覆盖词作、作曲、精修（30+ 节点与 DAW）、封面生成、MV 视频生成、多语言旁白、LoRA 训练与作品管理，数据不出本地。要求自有 Linux/其他系统 beta 机器与 24GB 显存，安装占 30.4–33.7 GB 磁盘。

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

- 乐谱先行（ABC/MIDI 可编辑）再合成演唱，支持段替换与续写
- Refiner 提供三十余个处理节点与内置 DAW，可导出 REAPER/DAWproject
- LoRA 训练自定义歌曲风格，支持多卡；C2PA 内容凭证写入每次下载
- 提供 OpenAPI 3.1 接口与 MCP server，支持 Claude Code 等 MCP 客户端

## 适用场景

- 在自己 GPU 上写词生曲，保留歌曲与模型数据本地化
- 为生成的歌曲做分轨、母带与乐谱编辑混音
- 用自己的乐器录音训练 LoRA 教模型演唱
- 为歌曲生成封面与 MV 视频

## 场景标签

`图像生成` `视频生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L3: **Ruach Studio — a free, open-source, local AI music generator (an open alternative to SUNO), powered by YuE2-RS-FTW
> L17: **Songs from words, on your own machine.** A full studio around **YuE2**, the open song model: write the style and 
> L22: > - **Eight rooms on one page**: the Musician makes the song, the Writer writes it, the Refiner finishes it, the Ar

## 星数曲线

```mermaid
xychart-beta
    title "igrbible/Ruach_Studio 星数(近 17 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 106 --> 181
    line [112, 122, 125, 128, 135, 141, 144, 146, 149, 152, 155, 157, 158, 169, 173, 174, 175]
```

2026-12-05 112 → 2026-12-24 175（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `c37e156edca5` · [字段定义](../../DATASET.md)*
