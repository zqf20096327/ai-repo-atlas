# JackYBT/zero-gradient-chess

⭐ 11 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/JackYBT/zero-gradient-chess) · 个人维护

**LLM 手写神经权重国象引擎的实验结果与溯源仓库**

记录三项实验：由三个语言模型分别编写国象引擎，评估函数为神经网络、每个权重由模型手动设定，无梯度训练或参数搜索。仓库提供最终 Elo 结果、PURE NET 规则边界、权重可再生成的溯源证据（指纹、沙箱隔离、git 历史、转录）、比赛框架与审计工具、论文 LaTeX 源码。面向国象引擎研究者与可解释性研究者，可复现实验并接收社区贡献。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个权重由语言模型手动设定，零梯度训练，权重文件可逐张量重生成
- 提供指纹比对、OS 沙箱隔离、git 历史与作者转录等溯源证据
- 包含比赛框架、评级拟合、审计与自测工具及 PURE NET 设计审计记录
- 附技术论文（LaTeX 源码、图脚本、PDF）与 Lichess bot 运行配置

## 适用场景

- 复现或检验 LLM 手写权重的引擎实验结果
- 研究小规模手工神经网络的棋力与可解释性
- 在 Lichess 上以 bot 形式运行其中的引擎

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L89: |`paper/`|The technical paper (LaTeX source, figure script, PDF).|
> L42: - **Regenerate.** `sh provenance/reproduce.sh` rebuilds every final entry's weights from the
> L117: Contributions: contributor guide.

## 星数曲线

```mermaid
xychart-beta
    title "JackYBT/zero-gradient-chess 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-15", "2026-12-24"]
    y-axis "stars" 8 --> 12
    line [9, 10, 11, 11]
```

2026-12-02 9 → 2026-12-24 11（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `e7db0ecbc5e4` · [字段定义](../../DATASET.md)*
