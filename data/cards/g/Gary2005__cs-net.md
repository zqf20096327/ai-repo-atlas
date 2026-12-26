# Gary2005/cs-net

⭐ 155 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Gary2005/cs-net) · [官网](https://gary2005.github.io/cs-net/) · 个人维护 · 中文 README

**CS2 比赛录像的本地 AI 分析与 3D 回放工具**

读取 Counter-Strike 2 的 .dem 录像文件，在本地运行 Transformer 模型生成 AI 预测：回合胜率、每名玩家五项指标、对枪胜负弧线，并内置 3D 回放页面（玩家、烟雾、燃烧、击杀信息、小地图）。由 Flask + SQLite 组成的 web 应用提供录像库管理、玩家数据聚合与 PNG 分享。推理只接受经温度校准的权重；两个模型共 665 MB 存放于 Hugging Face，可自动切换镜像下载。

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

- 本地运行的 AI 预测面板：回合胜率、玩家五头指标、对枪胜负
- .dem → .csz 抽取器按每 tick（≈64Hz）采样，含烟雾体素与火焰单元，经 Go 侧通道读取
- 3D 回放工作室（Flask + Three.js）与录像库管理
- 权重仅从 Hugging Face 下载一次，失败时自动切换 hf-mirror.com

## 适用场景

- 回放自己的 CS2 比赛录像并查看 AI 胜率与对枪预测
- 聚合多场录像生成玩家瞄准/影响统计
- 离线环境使用含权重的完整版分析录像

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L26: cs-net v5 is an AI analysis tool that runs locally, with 3D replay built in.
> L131: 5. **Turn on AI** — bottom of the replay page: **AI 预测面板** (round win chance,
> L132:  per-player five heads) and **AI 对枪** (who wins the next duel, as an arc).

## 星数曲线

```mermaid
xychart-beta
    title "Gary2005/cs-net 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 116 --> 158
    line [119, 120, 121, 123, 124, 126, 130, 136, 137, 139, 140, 141, 143, 144, 147, 148, 149, 151, 152, 154, 155]
```

2026-11-27 119 → 2026-12-26 155（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `89017127d4c2` · [字段定义](../../DATASET.md)*
