# igrbible/Ruach_Studio

⭐ 181 · C++ · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/igrbible/Ruach_Studio) · [官网](https://ruachstudio.art) · 组织维护

**本地运行的 AI 音乐生成工作台，覆盖作曲到 MV**

围绕 YuE2 开放歌曲模型构建的一体化音乐工作台，在本机 NVIDIA GPU 上运行：Writer 写词、Musician 先生成 ABC 乐谱再合成演唱（最长 8 分钟）、Refiner 提供 30+ 节点画布与内置 DAW、Artist 生成封面、Videographer 剪辑 MV（beta）、Narrator 十二语言朗读、Librarian 管理所有版本、Trainer 在本机做 LoRA 训练。安装占用 30–247 GB 磁盘，不支持 Colab 等免费云 GPU，页面可整页切换 13 种语言，并提供 OpenAPI 与 MCP 服务器。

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

- 先乐谱后演唱：ABC 乐谱可在 piano roll 中编辑，支持导入自有乐谱/MIDI 或续写
- 八个功能室：作曲、写词、精修/DAW、封面、MV、朗读、素材库、LoRA 训练
- 提供 OpenAPI 3.1 与 MCP 服务器，可接入 Claude Code/Claude Desktop
- 所有生成数据保留在本机，页面不加载外部资源

## 适用场景

- 在本机 GPU 上从歌词与风格描述生成完整歌曲
- 对生成音乐做分轨、混音、响度归一等后期精修
- 用自己的歌曲训练 LoRA 适配器
- 从歌词生成封面与配套音乐视频

## 场景标签

`图像生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L3: **Ruach Studio — a free, open-source, local AI music generator (an open alternative to SUNO), powered by YuE2-RS-FTW
> L13: > **⚠ Not on free cloud GPUs.** Ruach Studio does not run on Google Colab, Kaggle or any free notebook GPU, so don'
> L22: > - **Eight rooms on one page**: the Musician makes the song, the Writer writes it, the Refiner finishes it, the Ar

## 星数曲线

```mermaid
xychart-beta
    title "igrbible/Ruach_Studio 星数(近 20 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 106 --> 187
    line [112, 122, 125, 128, 135, 141, 144, 146, 149, 152, 155, 157, 158, 169, 173, 174, 175, 178, 179, 181]
```

2026-12-05 112 → 2026-12-27 181（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `93297a703283` · [字段定义](../../DATASET.md)*
