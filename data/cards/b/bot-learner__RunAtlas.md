# bot-learner/RunAtlas

⭐ 4 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/bot-learner/RunAtlas) · [官网](https://bot-learner.github.io/RunAtlas/) · 个人维护 · 中文 README

**给 ML 研究者的本地实验跟踪与可视化工具**

本地机器学习实验跟踪工具：Python SDK 记录指标、终端输出与文件，配套 dashboard 服务器做实时可视化，支持多 seed 统计、交互式离线 HTML 报告、自适应平滑与逐图独立坐标轴。经 nvidia-smi 监控 GPU 利用率/内存/温度/功率；可导出 CSV/ZIP/PNG/SVG/PDF。Python 3.10+，SDK 与服务器仅用标准库，零第三方运行时依赖，无需 Docker 或云账号，数据默认存于本地 runatlas_data 目录。0.9.2 起附带可离线安装的 Codex skill。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零第三方 Python 运行时依赖，pip 安装不影响训练环境
- 多 seed 统计聚合与交互式离线 HTML 报告
- GPU 利用率、内存、温度、功率监控
- 可离线安装的 Codex skill，用自然语言接入记录调用

## 适用场景

- 本地记录并对比多次训练实验的指标曲线
- 调查 loss 突刺时查看同 run 的日志与 GPU 图表
- 以 Publication 模式导出图表用于报告
- 无网络环境下缓存数据、恢复后同步

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L3:  Track and compare ML runs locally.
> L22: RunAtlas supports multi-seed statistics, interactive offline HTML reports and adaptive smoothing. Each chart has it
> L35: > **Using Codex?** Install the RunAtlas skill and describe what you want to track. Codex can choose the API calls a

## 星数曲线

```mermaid
xychart-beta
    title "bot-learner/RunAtlas 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-01 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `13ebec1550a7` · [字段定义](../../DATASET.md)*
