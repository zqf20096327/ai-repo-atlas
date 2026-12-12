# wonsukchoi/domain-experts

⭐ 36 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/wonsukchoi/domain-experts) · [官网](https://domainexperts.dev/) · 个人维护

**给 AI agent 加载的职业专家角色定义库，含安装 CLI**

开源的职业角色定义库：把真实从业者的心智模型、决策阈值与失败模式整理成 SKILL.md 格式的角色文件，按 O*NET 1,016 种职业分类组织，当前有 957 个角色草案。提供 npx CLI 做 match/add/init 安装，并可为 Claude Code、Codex、Gemini CLI、Cursor 等工具生成 /domain-expert 斜杠命令；路由技能按需加载具体角色以控制 token 开销。角色经多道流水线与 CI lint 校验，附带可复现的评测脚本；法律、医疗、财务类角色带免责声明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 957 个职业角色定义，覆盖 O*NET 分类 91.2%（927/1,016）
- npx CLI 一条命令匹配并安装角色到 ./.claude/skills/
- 为 7 种 agent 工具生成 /domain-expert 斜杠命令
- 附带可复现评测脚本 evals/run_evals.py 与 parity 对照

## 适用场景

- 让 agent 以特定职业专家的推理框架审查合同或做财务判断
- 为 Claude Code/Cursor 等工具批量安装领域角色技能
- 以 O*NET 分类为参照查找冷门职业的专家角色定义

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L18: Open source library of **job role definitions** — the actual mental models, decision thresholds, and failure modes 
> L37: > **If you `git clone` this repo instead of using the CLI:** do not point your tool's skill-discovery at `roles/` d
> L151: **957 roles drafted** (927 mapped to an O*NET occupation, 30 custom; 957 at spec 2, 0 awaiting upgrade), across 10

## 星数曲线

```mermaid
xychart-beta
    title "wonsukchoi/domain-experts 星数(近 12 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 24 --> 37
    line [25, 27, 28, 27, 28, 29, 30, 31, 32, 34, 36, 36]
```

2026-11-13 25 → 2026-12-12 36（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e371a750efd2` · [字段定义](../../DATASET.md)*
