# ml4t/skills

⭐ 54 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/ml4t/skills) · [官网](https://ml4trading.io) · 个人维护

**为 AI 编码代理提供量化交易 ML 方法论的技能清单**

把《Machine Learning for Algorithmic Trading》一书的量化研究流程整理为 61 个独立 SKILL.md 文件，供编码代理在运行时读取：覆盖概念（数据泄漏、前视偏差、回测过拟合）、数据、特征、验证、回测、组合、多代理、生产与工作流等 10 个类别。每个技能采用问题→错误代码→正确代码→护栏→清单的结构，前段用 polars、numpy、scikit-learn 等标准工具教学，末段可选指向 ml4t-* 生产库。仓库仅含 Markdown，无可执行脚本、无网络调用；分发方式为 git clone 加 scripts/install.sh 展平目录并以符号链接安装。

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

- 61 个 SKILL.md 技能，按 10 个类别组织，映射书中章节
- 概念优先的 WRONG/CORRECT 模式与护栏清单
- 纯 Markdown 文件，无脚本、无钩子、无 MCP、无网络调用
- scripts/install.sh 支持符号链接或复制安装、--prune/--uninstall

## 适用场景

- 让 Claude Code/Codex 等编码代理按防泄漏规范做量化特征工程
- 为回测与交叉验证引入防止过拟合的方法约束
- 在策略从研究到上线前做风险与治理检查

## 场景标签

`金融量化` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: 61 standalone skills that teach AI coding assistants the Machine Learning for Trading workflow from *Machine Learnin
> L9: Each skill is a plain `SKILL.md` file with YAML frontmatter and concise procedural guidance. Installing them means p
> L43: Nothing on their own. Every skill in this repository is Markdown: no executable scripts, no hooks, no MCP servers, 

## 星数曲线

```mermaid
xychart-beta
    title "ml4t/skills 星数(近 14 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 32 --> 56
    line [36, 37, 34, 41, 42, 44, 47, 48, 49, 50, 52, 53, 54, 54]
```

2026-11-01 36 → 2026-12-04 54（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `847a06c8854e` · [字段定义](../../DATASET.md)*
