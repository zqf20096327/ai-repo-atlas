# reacher-z/vidground

⭐ 51 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/reacher-z/vidground) · [官网](https://arxiv.org/abs/2604.05117) · 个人维护 · 中文 README

**视频问答训练数据的视觉必要性过滤器：剔除无需看视频即可作答的样本**

VidGround 是与论文配套发布的数据清洗组件：针对视频后训练数据集中“不看视频也能答对”的问题，用文本探针（text-only probe）的预测日志进行比对筛选，仅保留需要视觉证据的样本，并为每次清洗输出机器可读的审计摘要。它本身不运行模型、不调用 API、不处理视频，用户需自行运行文本模型并保存结构化探针日志；训练启动器与论文评测脚本不包含在内。以 Python 包与 CLI 提供，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于文本探针日志的 JSONL 数据过滤，精确 Unicode 感知答案匹配
- 每次清洗生成机器可读审计摘要，含探针覆盖率检查
- 原子写入输出文件，失败运行不覆盖已有结果
- 提供 vidground-filter CLI 与 Python 库两种用法

## 适用场景

- 清洗视频 QA/后训练数据集，移除文本可答样本
- 为数据清洗流程留存可审计的过滤记录
- 按论文口径筛选视频多模态训练语料

## 场景标签

 · 领域:机器学习/数据集构建

## 证据(README 行号)

> L16: The released package is a deterministic curation component. It does not
> L23: - A validated JSONL filter for audited text-only probe outputs.
> L91: Run the probe with the question and options only. It must not receive video

## 星数曲线

```mermaid
xychart-beta
    title "reacher-z/vidground 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-20", "2026-12-26"]
    y-axis "stars" 50 --> 59
    line [58, 54, 51, 51]
```

2026-11-27 58 → 2026-12-26 51（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `e21980473340` · [字段定义](../../DATASET.md)*
