# rsaz/PythonCodingGuidelines

⭐ 11 · HTML · MIT · 推送 2026-12-13 · [GitHub](https://github.com/rsaz/PythonCodingGuidelines) · [官网](https://rsaz.github.io/PythonCodingGuidelines/) · 个人维护

**面向人类与 AI 编码代理的 Python 3.12+ 编码规范（95 条规则）**

一套 Python 编码规范与配套工具：95 条规则带稳定 ID 和 MUST/SHOULD/MAY 级别，每条标注执行工具（uv、Ruff、mypy、pytest、pre-commit）。人类通过交互式站点查阅与搜索规则；AI 代理读取 AGENTS.md 与 rules.toml 获取规则及其理由，llms.txt 提供全量索引。仓库提供 pyproject/pre-commit/CI 模板和一个遵循全部规则的示例包。内容为 living document，接受带测量依据的规则挑战。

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

- 95 条规则带稳定 ID 与级别，可被评审引用、CI 强制执行
- AGENTS.md + rules.toml + llms.txt 供 AI 代理读取规则
- 提供模板（pyproject.toml、pre-commit、CI workflow）与示例包
- 四道验证门：ruff format/check、mypy、pytest

## 适用场景

- 为团队建立可被工具检查的 Python 编码规范
- 让 AI 编码代理按统一规则修改代码并通过验证门
- 评审 AI 生成代码时引用规则 ID 标注违规项
- 搭建新仓库时直接套用模板与 CI 配置

## 场景标签

 · 领域:软件开发规范/工具链

## 证据(README 行号)

> L16: These are the rules, tools and practices for writing Python that people can read, machines can check, and AI agents
> L32: **AI agents:** read `AGENTS.md` for the working rules and `rules.toml` for the rationale. `llms.txt` indexes everyt

## 星数曲线

```mermaid
xychart-beta
    title "rsaz/PythonCodingGuidelines 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-19", "2026-12-22"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-16 10 → 2026-12-22 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `c1a9fba967d4` · [字段定义](../../DATASET.md)*
