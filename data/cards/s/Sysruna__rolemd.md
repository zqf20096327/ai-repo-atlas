# Sysruna/rolemd

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/Sysruna/rolemd) · [官网](https://www.sysruna.com/oss/rolemd) · 组织维护

**为 AI agent 提供可编译的角色定义与管辖护栏规范**

rolemd 定义 ROLE.md 开放规范：基于 ISCO-08 职业分类与 ISIC Rev.5 行业分类的角色文件，通过 YAML frontmatter 承载机器可校验的策略（风险层级、自治级别、许可/禁止清单），叠加行业、司法辖区与运营 overlay 后由编译器做单调安全合并（风险取最大、自治取最小、permit 取交集），输出不超过 150 行的 token 预算 bundle，并可导出为 SKILL.md 与 AGENTS.md 格式。仓库附带 Python 编译器、验证器 CLI、31 个种子工件与 JSON Schema 合同。面向需要为 AI agent 规范化职业权限与合规约束的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ROLE.md 双层格式：严格 YAML 策略 frontmatter + 结构化判断 Markdown
- 单调安全合并：组合结果只会收紧不会放宽安全约束
- 导出兼容 SKILL.md 与 AGENTS.md 生态格式
- 编译产物 150 行 token 上限，支持 urn+sha256 摘要固定

## 适用场景

- 为跨模型/运行时的 AI agent 定义标准化职业角色与权限上限
- 按国家与行业叠加合规护栏（如 KR/US/EU 司法辖区条款）
- 将角色 bundle 导出为 SKILL.md/AGENTS.md 供 agent 框架使用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: **Standardized, compilable occupational roles and jurisdictional guardrails for AI agents — anchored to ISCO-08 and
> L14: While the agentic ecosystem already standardizes tool calls (`MCP`), coding conventions (`AGENTS.md`), and task pro

## 星数曲线

```mermaid
xychart-beta
    title "Sysruna/rolemd 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `0e49b16a3519` · [字段定义](../../DATASET.md)*
