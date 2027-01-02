# reacher-z/vidground

⭐ 51 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/reacher-z/vidground) · [官网](https://arxiv.org/abs/2604.05117) · 个人维护 · 中文 README

**视频 QA 数据集策展人的纯文本探针过滤工具**

配套论文的确定性数据策展包：用户在本地运行自己的纯文本模型并保存探针日志，本工具对 JSONL 日志做 Unicode 感知的精确答案匹配，剔除无需看视频即可作答的样本，保留需要视觉证据的样本，并为每次策展运行输出机器可读的审计摘要。不含训练启动器与论文评测运行器，不下载模型、不调用 API、不再现论文指标；要求每条输入一一对应探针记录，拒绝格式错误与重复 ID。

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

- 纯文本探针日志的 JSONL 过滤器，含探针覆盖率检查
- Unicode 感知的精确答案匹配，不做自由文本答案抽取
- 每次运行生成机器可读审计摘要，原子写入输出
- 提供 CLI（vidground-filter）与 Python 库两种用法

## 适用场景

- 清洗视频问答后训练数据集，剔除无需视觉即可作答的样本
- 审计探针日志的格式与覆盖率后再估计模型对视频的依赖率
- 为多选题数据统一答案格式并比较两批数据的保留率

## 场景标签

 · 领域:多模态数据策展/研究工具

## 证据(README 行号)

> L16: The released package is a deterministic curation component. It does not
> L23: - A validated JSONL filter for audited text-only probe outputs.

## 星数曲线

```mermaid
xychart-beta
    title "reacher-z/vidground 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-16", "2026-12-20", "2027-01-02"]
    y-axis "stars" 50 --> 59
    line [58, 54, 51, 51]
```

2026-12-03 58 → 2027-01-02 51（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `5236082f5b20` · [字段定义](../../DATASET.md)*
