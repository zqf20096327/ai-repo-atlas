# igrbible/Ruach_Studio

⭐ 193 · C++ · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/igrbible/Ruach_Studio) · [官网](https://ruachstudio.art) · 个人维护

**本地 AI 音乐生成工作站：在你自己的显卡上从歌词生成整首歌**

围绕开源歌曲模型 YuE2 构建的本地音乐工作站，自带微调模型 YuE2-RS-FTW-4.6B，输入歌词与风格即在用户自己的 GPU 上作曲、演唱并渲染整首歌（最长八分钟），全部数据留在本地。页面按八个功能室组织：写词、生成、精修、封面与视频生成、朗读、素材库与 LoRA 训练；乐谱以 ABC 先行生成并可在钢琴卷帘中编辑，内置类 ComfyUI 节点画布与 DAW。安装需自备 NVIDIA 显卡（最低 6 GB，全功能 24 GB），磁盘占用约 30–250 GB，并在本机构建 C++/CUDA 引擎；Windows 提供打包版，Linux 为 AppImage，Mac 为实验性。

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

- 八个功能室：作曲、写词、精修、封面/视频、朗读、素材库与 LoRA 训练
- 乐谱先行的 ABC/MIDI 编辑与钢琴卷帘，支持分节替换与双种子复现
- Refiner 含 30+ 节点（分离、响度、转 MIDI）与 DAW，可导出 REAPER/DAWproject 工程
- 本地优先：歌曲与设置不离开本机，提供 API 与 MCP 服务器供脚本调用

## 适用场景

- 在本地显卡上从歌词与风格生成整首歌曲
- 编辑模型生成的乐谱并做分节修改与扩展
- 用 LoRA 在自己的歌曲上训练专属模型
- 为歌曲生成封面、音乐视频与多语言旁白

## 场景标签

`图像生成` `视频生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L5: **A free, open-source, local AI music generator (an open alternative to SUNO): write the words and a style, and the 
> L37: **Songs from words, on your own machine.** A full studio around **YuE2**, the open song model: write the style and 
> L42: > - **Eight rooms on one page**: the Musician makes the song, the Writer writes it, the Refiner finishes it, the Ar

## 星数曲线

```mermaid
xychart-beta
    title "igrbible/Ruach_Studio 星数(近 23 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 104 --> 201
    line [112, 122, 125, 128, 135, 141, 144, 146, 149, 152, 155, 157, 158, 169, 173, 174, 175, 178, 179, 181, 183, 191, 193]
```

2026-12-05 112 → 2027-01-01 193（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `9a4868e6ff01` · [字段定义](../../DATASET.md)*
