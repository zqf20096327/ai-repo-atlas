# microsoft/neuro-formal-verification

⭐ 21 · Python · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/microsoft/neuro-formal-verification) · [官网](https://arxiv.org/abs/2608.21516) · 组织维护

**面向开发者的神经-形式化代码验证研究工具与基准**

微软发布的神经-形式化验证（NFV）研究仓库：用 AI agent 将代码意图、代码与环境翻译为形式化模型，再交由 Dafny 或 Lean 等程序验证器给出证明式判定或见证反例。提供两件产物：论文与 nfv-micro-bench 数据集（206 条），以及可在 GitHub Agentic Workflows 或本地 Docker 中运行的神经-形式化代码审查原型。定位为研究复现与授权实验用途，README 明确说明反例不等于已确认的源码缺陷、未反证也不证明正确。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI agent 负责意图形式化翻译，正确性判定交由形式化验证器
- 支持 Dafny（默认，配 Z3）与 Lean 两种验证后端，镜像内置双工具链
- 提供 nfv-micro-bench 基准数据集（206 条）与论文工件
- 可用 GitHub Actions 自动审查并留证据链接评论，或本地 Docker 输出 Markdown 报告

## 适用场景

- 让 PR 审查把非正式意图转成可检验性质并寻求证明
- 复现神经-形式化推理研究实验与基准结果
- 本地用编码 agent 对变更做证明式验证尝试

## 场景标签

`代码审查` `模型评测` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Neuro-Formal Verification (NFV) is a set of techniques to answer questions about code with high
> L21: - **Neuro-formal code reviewer:** a research prototype that investigates whether
> L27:  or a local Docker-backed coding-agent skill.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/neuro-formal-verification 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2027-01-01 21 → 2027-01-02 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `046e65940e06` · [字段定义](../../DATASET.md)*
