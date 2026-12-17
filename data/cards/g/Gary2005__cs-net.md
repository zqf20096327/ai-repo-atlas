# Gary2005/cs-net

⭐ 144 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Gary2005/cs-net) · 个人维护 · 中文 README

**本地运行的 CS2 比赛录像 AI 分析与 3D 回放工具**

读取 Counter-Strike 2 的 .dem 录像文件，提取为压缩的 .csz 格式（每 tick 采样，含烟雾体素与火焰单元），并在 Flask + Three.js 的 Web 应用中提供 3D 回放、选手数据聚合与 AI 预测面板（回合胜率、对枪胜负）。模型权重共 665 MB 托管于 Hugging Face，应用内一键下载并自动切换镜像。需 Python ≥ 3.10；另提供免 Python 的 Windows x64 zip 版本。游戏内容资产受 Valve 版权约束，代码部分为 MIT。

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

- .dem → .csz 精确编解码（save/load 位级一致），≈64Hz 逐 tick 采样
- Go side-channel 解析烟雾体素与火焰单元
- AI 预测面板：回合胜率、选手五头输出、对枪胜负弧线
- 模型下载脚本自动探测 huggingface.co 并回退 hf-mirror.com

## 适用场景

- 本地扫描/上传 CS2 录像并在浏览器中回放分析
- 跨平台跟踪同一 Steam 账号的选手数据
- 查看回合胜率与对枪胜负的 AI 预测

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L26: cs-net v5 is an AI analysis tool that runs locally, with 3D replay built in.
> L95: 5. **Turn on AI** — bottom of the replay page: **AI 预测面板** (round win chance,
> L96:  per-player five heads) and **AI 对枪** (who wins the next duel, as an arc).

## 星数曲线

```mermaid
xychart-beta
    title "Gary2005/cs-net 星数(近 17 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 110 --> 147
    line [113, 114, 117, 119, 120, 121, 123, 124, 126, 130, 136, 137, 139, 140, 141, 143, 144]
```

2026-11-18 113 → 2026-12-17 144（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `911cb32d3eea` · [字段定义](../../DATASET.md)*
