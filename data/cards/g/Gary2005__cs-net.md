# Gary2005/cs-net

⭐ 160 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Gary2005/cs-net) · [官网](https://gary2005.github.io/cs-net/) · 个人维护 · 中文 README

**CS2 比赛回放的本地 AI 分析与 3D 回放工具**

基于 Transformer 的深度学习框架，解析 Counter-Strike 2 的 .dem 回放文件：将每场 demo 抽取为 .csz 格式，提供 Flask + SQLite 的 Web 应用管理 demo 库与玩家统计页，配合 Three.js 的 3D 回放视图（玩家、投掷物、烟体积、火区、击杀信息等）。AI 面板输出回合胜率、每玩家五项预测和对枪胜者弧线，推理仅接受经过温度校准的权重。面向 CS2 玩家与社区，本地运行，提供 Windows 免环境 zip 与源码两种使用方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Transformer 模型输出回合胜率、五项玩家预测与对枪胜者预测，仅接受校准后权重
- .dem → .csz 精确编解码（bit-identical），每 tick 采样，Go side-channel 读取烟/火体素
- Flask Web 应用管理 demo 库、玩家聚合页与一键全库 AI 分析缓存
- 模型权重托管在 Hugging Face，下载脚本自动切换 hf-mirror 镜像

## 适用场景

- 本地回放自己的 CS2 demo 并观看 3D 复盘
- 查看玩家档案中的瞄准/影响力统计与 AI 数据页
- 上传 5E 平台打包的 demo 批量入库并自动跑 AI 分析
- 生成带 logo 的比赛数据分享图片

## 场景标签

 · 领域:游戏/电竞数据分析

## 证据(README 行号)

> L5:  A CS2 3D AI analysis and replay tool
> L28: cs-net v5 is an AI analysis tool that runs locally, with 3D replay built in.
> L133: 5. **Turn on AI** — in the right sidebar's **Analysis** switches on the replay page:

## 星数曲线

```mermaid
xychart-beta
    title "Gary2005/cs-net 星数(近 21 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 121 --> 163
    line [124, 126, 130, 136, 137, 139, 140, 141, 143, 144, 147, 148, 149, 151, 152, 154, 155, 157, 158, 160, 160]
```

2026-12-04 124 → 2027-01-02 160（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b820ea802c4e` · [字段定义](../../DATASET.md)*
