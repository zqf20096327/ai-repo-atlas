# reacher-z/vidground

⭐ 51 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/reacher-z/vidground) · [官网](https://arxiv.org/abs/2604.05117) · 个人维护

**视频问答数据集的纯文本探针过滤库：剔除无需看视频即可作答的样本**

VidGround 是论文《Watch Before You Answer: Learning from Visually Grounded Post-Training》配套的数据筛选组件。其机制：用户自行运行纯文本模型（仅输入问题与选项、不提供视频帧）并将预测保存为探针日志，本包对探针日志与原数据集做规范化字符串匹配，剔除无需视觉证据即可回答的样本，保留需要看视频的样本，并为每次筛选生成机器可读的审计摘要。包含 CLI（vidground-filter）与 Python 库接口；不包含模型下载、训练启动器或论文评测复现。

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

- 确定性 JSONL 过滤器：按纯文本探针日志剔除无需视觉证据的样本
- 每次筛选生成机器可读审计摘要，含探针覆盖率检查
- 精确的 Unicode 感知答案匹配，拒绝畸形记录、重复 ID 与缺失覆盖
- 提供 vidground-filter CLI 与 Python 库（curate_dataset）两种使用方式

## 适用场景

- 清洗视频问答后训练数据集，去掉可盲答的问题
- 对筛选结果留档审计，检查探针覆盖完整性
- 为多选题数据准备需要视觉证据的训练子集

## 场景标签

 · 领域:多模态/数据集策展

## 证据(README 行号)

> L16: The released package is a deterministic curation component. It does not
> L23: - A validated JSONL filter for audited text-only probe outputs.
> L150: The repository does not redistribute the datasets used in the paper or claim

## 星数曲线

```mermaid
xychart-beta
    title "reacher-z/vidground 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-16", "2026-12-20", "2026-12-25"]
    y-axis "stars" 50 --> 59
    line [58, 54, 51, 51]
```

2026-11-26 58 → 2026-12-25 51（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `499d98f1cc57` · [字段定义](../../DATASET.md)*
