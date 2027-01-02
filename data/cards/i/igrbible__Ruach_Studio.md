# igrbible/Ruach_Studio

⭐ 195 · C++ · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/igrbible/Ruach_Studio) · [官网](https://ruachstudio.art) · 个人维护

**本地开源 AI 音乐生成工作室：输入词与风格整曲成歌**

围绕开源歌曲模型 YuE2 构建的本地音乐工作站：写风格与歌词后由模型作曲、演唱并渲染整曲，所有文件留在本地 GPU 上。包含八个房间：作曲（先出 ABC 乐谱可钢琴卷帘编辑）、写词、Refiner 30+ 节点与 DAW、封面画师（Qwen-Image）、MV 摄影（MiniMax H3）、十二语言旁白（Drama 3）、作品管理库与 LoRA 训练器。提供 OpenAPI 与 MCP 接口。需自备 NVIDIA 显卡（6 GB 起短曲），不支持免费云 GPU，安装占 30 GB 以上磁盘。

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

- 本地整曲生成：作曲、演唱、渲染，最长八分钟，乐谱先行可编辑
- 八个房间覆盖写词、精修、封面、MV、旁白、素材库与 LoRA 训练
- 提供 OpenAPI 3.1 与 MCP 服务器接入 Claude Code 等客户端
- Windows/Linux 提供安装包，数据不出本机

## 适用场景

- 用自己的显卡整曲生成歌曲并保留全部工程文件
- 用 LoRA 训练器教模型唱自己的歌
- 为歌曲生成封面与 MV 关键帧
- 通过 REAPER 工程或 DAWproject 导入自己的 DAW 精修

## 场景标签

`图像生成` `视频生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L5: **A free, open-source, local AI music generator (an open alternative to SUNO): write the words and a style, and the 
> L47: > - **Eight rooms on one page**: the Musician makes the song, the Writer writes it, the Refiner finishes it, the Ar
> L64: > - **Scripts and agents**: an API (OpenAPI 3.1) and an MCP server for Claude Code, Claude Desktop or any MCP clien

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `9851a3c7f0a3` · [字段定义](../../DATASET.md)*
