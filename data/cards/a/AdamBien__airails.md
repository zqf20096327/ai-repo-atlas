# AdamBien/airails

⭐ 76 · MIT · 推送 2026-12-06 · [GitHub](https://github.com/AdamBien/airails) · [官网](https://airails.dev) · 个人维护

**为 Java/Web 项目的 AI Agent 安装开发规范与技能包**

以 SKILLS.md/AGENTS.md 形式分发规范驱动的 BCE（SBCE）开发约定：提供 Java 25 CLI、MicroProfile 服务器、AWS CDK IaC、无依赖静态 Web 等技能包，按语言、语义、架构、技术、惯用、判断六层组合。安装向导需 JDK 25+，可全局或按项目安装到 claude/vibe/kiro/copilot/codex/goose 六种 agent 的技能目录，也提供免 JDK 的预打包 zip 下载与克隆源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 向导一条命令安装技能包到六种 agent 的技能目录，支持全局与项目级
- 技能按六层组合，低层决策被高层复用而不重复发现
- 覆盖 Java 服务器/CLI、Web、遗留系统迁移等多类 bundle
- 无 JDK 时可下载按 agent 预打包的 zip 解压使用

## 适用场景

- 让编码 agent 遵循统一的 Java 25 / Web 开发规范
- 为 MicroProfile 或 AWS CDK 项目配置 agent 技能
- 用迁移类技能把遗留系统或 Python 脚本转为 Java 25

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Home of Spec-Driven BCE (**sbce.space**) — development conventions, SKILLS.md, and AGENTS.md for building modern Jav
> L7: The `airails` wizard selects, downloads, and installs released skill bundles in one shot — globally into the home di
> L96: 1. **Linguistic** — wording and test shape. ears-tests: six EARS patterns, each mapping to a fixed precondition/tri

## 星数曲线

```mermaid
xychart-beta
    title "AdamBien/airails 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-25", "2026-11-26", "2026-12-07"]
    y-axis "stars" 58 --> 77
    line [59, 63, 64, 65, 66, 67, 69, 71, 72, 76, 76]
```

2026-11-07 59 → 2026-12-07 76（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6e81713e1748` · [字段定义](../../DATASET.md)*
