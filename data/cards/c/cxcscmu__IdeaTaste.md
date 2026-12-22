# cxcscmu/IdeaTaste

⭐ 35 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/cxcscmu/IdeaTaste) · [官网](https://cxcscmu.github.io/IdeaTaste) · 组织维护

**评测 LLM agent 研究品味的研究提案基准（ICLR'27）**

IdeaTaste 是一个评测研究品味（research taste）的基准：LLM agent 与人类研究者阅读截至 2025 年冻结的同一文献语料，agent 生成研究提案，与对应社区 2026 年实际发表的论文在引用文献和观点表述两个维度上做匹配与多样性比较，得到四个指标；人类专家对双方做盲审。覆盖 ml_systems、code_generation、world_models、auto_research 四个研究领域，提供 generate 与 evaluate 两个命令，调用付费 API，300 个提案最多需 6,000 次 agent 调用。面向研究 agent 与科学发现方向的研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四指标评测：引用匹配、观点匹配、引用多样性、观点多样性
- 四种提案生成方法（free/topic/landscape/frontier）可扩展
- 任何 OpenAI 兼容端点加入 models.yaml 即可无需改代码接入
- 基准数据集约 530 MB，托管在 Hugging Face 数据集上

## 适用场景

- 量化比较不同 LLM agent 生成研究提案的水平
- 为 research agent 研究提供可复现的评测流水线
- 分析 LLM 与人类研究社区在选题方向上的重合度

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L12: IdeaTaste: LLM agents and human researchers read the same literature up to 2025; their citations and their ideas (p
> L16: IdeaTaste is a benchmark for research taste. LLM agents read a literature corpus frozen at 2025 and write research 
> L38: ideataste generate --method topic --model deepseek-v4-flash --area auto_research --n 300 --out runs/topic

## 星数曲线

```mermaid
xychart-beta
    title "cxcscmu/IdeaTaste 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-03", "2026-12-22"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-23 34 → 2026-12-22 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `dcbdad6bdcc4` · [字段定义](../../DATASET.md)*
