# JesusConwellpy/ai-security-methodology

⭐ 10 · MIT · 推送 2026-05-23 · [GitHub](https://github.com/JesusConwellpy/ai-security-methodology) · 个人维护

**面向 AI agent 的安全研究方法论知识库（83 篇文档，16 模块）**

以文档集合形式组织的安全研究方法论：83 篇自包含技术文档，按 Web 攻击、二进制利用、逆向、密码学、取证、AI/ML 攻击、后渗透、恶意软件分析、OSINT 等 16 个模块分类。每篇文档采用统一结构：触发条件、攻击面识别、决策树、含真实 payload 的核心技术、绕过策略、验证方法与常见陷阱。附 12 个 Claude Code skill 定义，按攻击面信号将 agent 路由到对应文档。未提供安装流程，使用方式为将相关文档作为上下文加载给执行安全研究的 AI agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 83 篇自包含技术文档，16 个模块按漏洞类型组织
- 统一文档结构：触发条件、决策树、payload、绕过与验证
- 12 个 skill 定义按攻击面信号路由 agent 到对应文档
- 附 payload 参考、字典、行业攻击面与报告模板等附属资料

## 适用场景

- 让 AI agent 在渗透测试时按决策树加载对应技术文档
- 安全评估中查询 payload 与 WAF 绕过变体
- 将安全知识以 skill 形式接入 Claude Code

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: > Security research methodology for AI agents — attack patterns, decision trees, techniques, and payloads organized 
> L41: 12 Claude Code skill definitions in `skills/` route AI agents to the right documentation based on attack surface si

## 星数曲线

```mermaid
xychart-beta
    title "JesusConwellpy/ai-security-methodology 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-28 10 → 2026-12-30 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7ce20eb798af` · [字段定义](../../DATASET.md)*
