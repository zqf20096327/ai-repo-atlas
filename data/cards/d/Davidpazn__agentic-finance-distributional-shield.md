# Davidpazn/agentic-finance-distributional-shield

⭐ 22 · Jupyter Notebook · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Davidpazn/agentic-finance-distributional-shield) · [官网](https://www.wiley.com/en-gb/agentic-finance-mathematics-architecture-and-governance-for-ai-agents-in-finance-p-9781394380879) · 组织维护

**Wiley《Agentic Finance》配套代码：140 例与 AI 代理分布风险护栏库**

Wiley 图书《Agentic Finance》的官方配套代码库：包含 15 章 140 个可运行示例、16 个章节笔记本（输出已提交可直接阅读），以及可 pip 安装的 `agentic_spine` 风险护栏库——类型化 Pydantic 提案、机构限制检查、蒙特卡洛 VaR/CVaR 与尾部损失概率，输出 execute/escalate/reject 并写入审计日志。全部离线运行：合成市场数据、mock 语言模型、固定种子，声明为教学代码而非交易系统；替换真实模型需另见文档。依赖仅 numpy 与 Pydantic，需 Python 3.9+，macOS/Linux 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `agentic_spine` pip 库：类型化合约、政策限额、蒙特卡洛 VaR/CVaR
- 四步决策管线：提案→机构护栏→分布护栏→执行/上报/拒绝并留审计日志
- 140 个测试过的示例与 16 个章节笔记本，可离线复现
- 5 个 Agent Skills 与 4 个 Claude Code hooks

## 适用场景

- 对照图书逐章运行并复现书中的示例与表格
- 在自己的交易决策代码中接入分布风险护栏
- 为 AI 代理交易提案增加 fail-closed 的限额与上报机制
- 用审计日志做治理问题的 RAG 检索讲解

## 场景标签

`金融量化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  The official companion code of Agentic Finance , the Wiley book by Miquel Noguer i Alonso and David Pacheco Aznar.
> L21: Everything runs offline and gives the same decisions every time: synthetic market data, mocked language models, fix
> L29: |**The risk shield**|`agentic_spine`, a library you install with pip: typed contracts, policy limits, Monte Carlo V

## 星数曲线

```mermaid
xychart-beta
    title "Davidpazn/agentic-finance-distributional-shield 星数(近 10 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 23
    line [10, 13, 14, 16, 17, 19, 20, 21, 22, 22]
```

2026-12-06 10 → 2027-01-02 22（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `7f6710657f08` · [字段定义](../../DATASET.md)*
