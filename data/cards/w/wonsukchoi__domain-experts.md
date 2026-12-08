# wonsukchoi/domain-experts

⭐ 32 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/wonsukchoi/domain-experts) · [官网](https://domainexperts.dev/) · 组织维护

**为 AI agent 提供职业专家角色定义库，按需加载专家推理**

开源的职业角色定义库：将真实从业者的心智模型、决策阈值与失败模式写成 SKILL.md 文件，AI agent 加载后按该专家方式推理。通过 npx CLI 匹配并安装角色到 ./.claude/skills/，或为多种 agent 工具安装 /domain-expert 斜杠命令自动匹配角色。角色经多轮流水线（对抗性批评、9 项准则评分、lint 检查）构建，带成熟度分级与可复现评测脚本；当前有 956 个角色草案，覆盖 O*NET 1,016 个职业中的 927 个。受监管角色（法律/医疗/金融）附明确免责声明。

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

- 956 个职业角色草案，O*NET 覆盖 927/1,016 个职业
- 角色经对抗性批评与 9 项准则评分流水线构建，CI 强制 lint
- 路由器技能按需加载单个角色文件，控制 token 消耗
- 提供可复现评测脚本（counterfactual 与 parity 两套）

## 适用场景

- 让 agent 以合同律师视角审查供应商合同
- 需要财务/市场等领域专家判断的个体创业者
- 为 agent 工具批量添加领域专家技能

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L18: Open source library of **job role definitions** — the actual mental models, decision thresholds, and failure modes 
> L26: npx domain-experts add lawyer-contracts   # installs into ./.claude/skills/
> L37: > **If you `git clone` this repo instead of using the CLI:** do not point your tool's skill-discovery at `roles/` d

## 星数曲线

```mermaid
xychart-beta
    title "wonsukchoi/domain-experts 星数(近 10 点)"
    x-axis ["2026-11-08", "2026-11-14", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-08"]
    y-axis "stars" 24 --> 33
    line [25, 27, 28, 27, 28, 29, 30, 31, 32, 32]
```

2026-11-08 25 → 2026-12-08 32（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `5d0ba9a0e7a5` · [字段定义](../../DATASET.md)*
