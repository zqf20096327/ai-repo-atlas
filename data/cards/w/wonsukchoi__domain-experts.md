# wonsukchoi/domain-experts

⭐ 38 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/wonsukchoi/domain-experts) · [官网](https://domainexperts.dev/) · 组织维护

**把各行业专家决策知识做成 AI agent 可加载的技能库**

开源的职业角色定义库：将律师、CFO 等从业者的心智模型、决策阈值与失败模式整理为 SKILL.md 格式的角色文件（现 958 个角色，覆盖 O*NET 1,016 种职业的 91.2%），供 AI agent 按需加载并以其推理方式回答。通过 CLI（npx domain-experts）安装角色或为多种 agent 工具生成斜杠命令；角色经多道流水线（起草、对抗式批评、9 项准则评分、CI lint）与评测脚本验证；MIT 许可，受监管领域角色附免责声明。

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

- 958 个角色定义覆盖 10 个类别，追踪 O*NET 1,016 种职业分类
- npx CLI 支持 match/add/init，并可为 Claude Code、Codex、Cursor 等工具安装 /domain-expert 命令
- 角色路由器技能按需加载，避免 200+ 文件全部进入系统提示的 token 开销
- 提供可复现评测脚本 run_evals.py 与 run_parity.py 及 CI 强制结构检查

## 适用场景

- 让 agent 以特定职业专家的推理框架回答领域问题
- 独立开发者/小团队在缺乏某领域专业判断时获取结构化决策参考
- 为 agent 工具批量安装与路由管理专家技能文件

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L18: Open source library of **job role definitions** — the actual mental models, decision thresholds, and failure modes 
> L37: > **If you `git clone` this repo instead of using the CLI:** do not point your tool's skill-discovery at `roles/` d

## 星数曲线

```mermaid
xychart-beta
    title "wonsukchoi/domain-experts 星数(近 12 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-20"]
    y-axis "stars" 26 --> 39
    line [27, 28, 27, 28, 29, 30, 31, 32, 34, 36, 38, 38]
```

2026-11-21 27 → 2026-12-20 38（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a3b8e2d9f4ca` · [字段定义](../../DATASET.md)*
