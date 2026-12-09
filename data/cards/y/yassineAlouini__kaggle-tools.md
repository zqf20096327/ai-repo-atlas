# yassineAlouini/kaggle-tools

⭐ 32 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/yassineAlouini/kaggle-tools) · 个人维护

**Kaggle 竞赛的 agent 技能集与 Python 工具库**

由竞赛实战教训提炼的两部分工具集：一是 9 个 Claude Code 插件形式的 agent 技能（SKILL.md），覆盖 CV 设计、离线重跑、vLLM 推理与 LoRA 微调、排行榜分析等 Kaggle 流程；二是 kaggle_tools Python 包，提供离线环境解析、原子化渐进提交、排行榜抓取与画图，以及提交前 lint 的 kt CLI。核心依赖仅 numpy/pandas/scikit-learn，Python 3.11+，重量级集成按 extra 可选安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个 agent 技能覆盖竞赛流程，每条建议关联来源竞赛结果
- ProgressiveSubmission 保证任意阶段失败后磁盘上仍有可提交文件
- kt CLI 提交前三级 lint（error/warning/info），检测 P100 等运行时陷阱
- 可选 extra 提供 Trackio/Optuna/LightGBM 系/Plotly/Kaggle API 集成

## 适用场景

- 指导 agent 按清单完成 Kaggle 竞赛的 CV 设计与提交流程
- 保证离线限时重跑的 notebook 一定产出有效提交
- 推送 kernel 前用 kt check 做 lint 检查
- 抓取并可视化公私榜排名与年度竞赛进度

## 场景标签

`编码 Agent` `微调` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L18: - **Agent skills**: a Claude Code plugin of 9 skills that guide an
> L22: - **Python package**: `kaggle_tools`, small utilities for
> L7: Agent skills and a small Python library for Kaggle competitions, built from what went

## 星数曲线

```mermaid
xychart-beta
    title "yassineAlouini/kaggle-tools 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-10 32 → 2026-12-09 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `e13c318d4fac` · [字段定义](../../DATASET.md)*
