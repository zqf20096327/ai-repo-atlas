# test1card/femis-skill

⭐ 45 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/test1card/femis-skill) · [官网](https://github.com/test1card/femis-skill) · 个人维护

**给工程师和 AI agent 的 FEM/CAE 治理技能包：GCI 网格无关性与 V&V 检查**

以 SKILL.md 为路由的 agent 技能：面向新装配、改模、审查已有结果三种情形，提供材料/边界条件/简化审查表、冒烟测试、五项结果核验（单位与质量平衡、力矩平衡、GCI 离散化不确定度等）、DIAGNOSTIC/QUALIFIED 两态声明规范，配套 8 个零依赖 Python 计算器（gci.py、units_check.py 等）、30 个领域参考文件、40 个离线评测用例，覆盖 Ansys/Abaqus/Nastran/OpenFOAM/COMSOL 等求解器生态。自身不运行求解器，需搭配 CLI/API/MCP 驱动。安装走 npm skills CLI 或 GitHub Releases 解包到 agent 技能目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个零依赖 Python 3.10+ 计算器，gci.py 输出 PASS/INCONCLUSIVE/REJECT/WARN 等退出码区分的判定
- 五步流程含独立审查线程要求与 DIAGNOSTIC/QUALIFIED 两态声明语言
- 30 个按需加载的求解器/领域参考文件与 references_index.json 索引
- 40 个冻结离线评测用例，含 8 组 accept/withhold 对照

## 适用场景

- 让 coding agent 在 Ansys/CalculiX 等求解中执行网格无关性 GCI 检查
- 审查已有 CAE 结果是否满足 QUALIFIED 声明标准
- 为 CAE 团队沉淀统一的 V&V 检查与运行记录模板

## 场景标签

 · 领域:工程仿真/CAE 治理

## 证据(README 行号)

> L1: # FEMis — A practical CAE playbook for engineers and AI coding agents
> L81: Install into your agent's skill directory via the `skills` CLI (keeps `SKILL.md`, `references/`, `scripts/`,
> L108: `femis` does not run solvers itself. Pair it with whichever CLI, API, or MCP server matches your stack

## 星数曲线

```mermaid
xychart-beta
    title "test1card/femis-skill 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 8 --> 48
    line [11, 13, 24, 35, 36, 37, 39, 44, 45, 45]
```

2026-12-03 11 → 2027-01-02 45（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `d5bc50a341b9` · [字段定义](../../DATASET.md)*
