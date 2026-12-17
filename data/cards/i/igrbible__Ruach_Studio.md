# igrbible/Ruach_Studio

⭐ 155 · C++ · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/igrbible/Ruach_Studio) · [官网](https://ruachstudio.art) · 组织维护 · 中文 README

**本地运行的开源 AI 音乐生成工作站，围绕 YuE2 模型提供创作到成片全流程**

在自有 NVIDIA GPU 上本地运行的 AI 音乐生成套件，以 YuE2-RS-FTW-4.6B 为默认模型，通过 yue2.cpp 引擎合成歌曲。八个功能房间覆盖歌词写作（可接云端聊天模型）、乐谱先行与钢琴卷帘编辑、30+ 节点的精修画布与 DAW、封面/视频生成、十二语种朗读、作品库管理与 LoRA 训练。提供安装包与浏览器界面，数据默认不出本机。模型权重为 CC BY-NC 4.0，公司使用需另行取得许可。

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

- 乐谱先行：以 ABC 写出旋律与和弦，可在钢琴卷帘编辑后生成
- Refiner 提供 30+ 精修节点（分轨、去噪、响度、转 MIDI）与 DAW
- 支持 LoRA 训练自有歌曲，多卡并行
- 提供 OpenAPI 3.1 接口与 MCP 服务器接入 Claude Code 等客户端

## 适用场景

- 在自己的 GPU 上从歌词生成完整歌曲而不上云
- 用 LoRA 教模型演唱自己的风格与乐器
- 对生成结果做分轨精修并导出到 REAPER/DAW 工程
- 为歌曲生成封面与节拍剪辑的音乐视频

## 场景标签

`图像生成` `视频生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L3: **Ruach Studio — a free, open-source, local AI music generator (an open alternative to SUNO), powered by YuE2-RS-FTW
> L17: **Songs from words, on your own machine.** A full studio around **YuE2**, the open song model: write the style and 
> L62: Around the model there is a whole studio of eight rooms: the **Musician** makes the song, the **Writer** writes it 

## 星数曲线

```mermaid
xychart-beta
    title "igrbible/Ruach_Studio 星数(近 11 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 108 --> 159
    line [112, 122, 125, 128, 135, 141, 144, 146, 149, 152, 155]
```

2026-12-05 112 → 2026-12-17 155（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `2f26a0bc036c` · [字段定义](../../DATASET.md)*
