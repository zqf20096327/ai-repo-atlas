# QAInsights/perf-skills

⭐ 24 · MIT · 推送 2026-12-15 · [GitHub](https://github.com/QAInsights/perf-skills) · [官网](https://jmeter.ai) · 组织维护

**给 AI 编码助手注入性能测试专业知识库的技能包**

面向性能测试场景的结构化知识库，以技能/规则文件形式注入 Claude Code、Cursor、Windsurf 等 AI 编码工具，按需加载上下文以节省 token。内容覆盖 JMeter、k6、Gatling、Locust、Artillery 等工具的脚本编写、动态值关联（correlation）、分布式执行、结果分析与 SLO 容量规划，含 LLM 推理压测专题。SKILL.md 做路由，按查询选择性加载对应参考文件；提供 Claude Code 插件、Qwen Code 技能、npx 等多种安装方式，并附 16 个评测用例。MIT 许可。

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

- SKILL.md 路由 + 按查询选择性加载参考文件，控制上下文体积
- 动态值关联（Dynamic Value Correlation）策略库，覆盖 OAuth/SAML/SSR/SPA 等场景
- 覆盖 JMeter/k6/Gatling/Locust/Artillery 及 LLM 推理压测与 SLO 容量规划
- 16 个评测用例验证技能输出质量

## 适用场景

- 让 AI 编码助手生成规范的开源压测脚本
- 排查 JSESSIONID/CSRF 等动态 token 关联失败问题
- 规划 LLM 推理服务的吞吐与 TTFT 压测
- 在团队中统一压测最佳实践（思考时间、断言）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: > **Turn your AI assistant into a senior performance engineer.** An opinionated, token-optimized knowledge base for 
> L14: `perf-skills` is a highly structured knowledge base designed specifically for AI coding assistants (like Claude, Cu
> L156: Here is how the knowledge base is organized. The entry point SKILL.md routes queries to specific reference guides 

## 星数曲线

```mermaid
xychart-beta
    title "QAInsights/perf-skills 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-18", "2026-12-23", "2026-12-26"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 24, 24]
```

2026-11-27 23 → 2026-12-26 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4a65e7622a4c` · [字段定义](../../DATASET.md)*
