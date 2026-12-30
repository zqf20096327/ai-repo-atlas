# dcefferty/OpenGEO

⭐ 173 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/dcefferty/OpenGEO) · [官网](https://dcefferty.github.io/OpenGEO/) · 个人维护

**检验页面改动能否提升 AI 答案引用率的可复现因果基准**

围绕生成式引擎优化（GEO）的公开基准与测试工具：通过配对实验——仅改动受测页面、固定文档集、对多个答案引擎重复提问——测量改动对引用率的影响，并输出带 95% 区间的引用率变化。每个结果附带预注册、语料哈希与原始模型响应，由 findings.json 台账驱动生成页面与 README 数据。附带 opengeo test 命令供用户在自己的页面上复现同类实验，约每问题 $0.30 成本；限制是只测合成阶段、不测检索发现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 配对设计使结果具因果性：仅页面改动，检索阶段固定
- 预注册+台账驱动构建，所有数字单一来源、不可漂移
- opengeo test 在用户自己的页面对真实竞争对手运行同类实验
- 提供 Claude skill 以自然语言发起并解读测试

## 适用场景

- 测试给页面加上具体答案数字后引用率是否提升
- 按引擎对比查看各轮已发布的实验发现
- 在花 API 费用前用 --dry-run 估算成本与检查前提

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L55: competitors? `opengeo test` runs the same paired, controlled experiment as every published
> L71: The rigour is in the defaults, so you don't have to know it to benefit from it: 24 runs per
> L120: Python 3.9+. The runner is standard library only; `numpy` is used for analysis.

## 星数曲线

```mermaid
xychart-beta
    title "dcefferty/OpenGEO 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 45 --> 184
    line [56, 69, 97, 173]
```

2026-12-26 56 → 2026-12-30 173（+117）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `30490a475af6` · [字段定义](../../DATASET.md)*
