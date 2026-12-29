# lufox-digital/go-development-skill

⭐ 15 · Shell · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/lufox-digital/go-development-skill) · 组织维护

**给 AI 编码 agent 提供企业级 Go 开发模式的开源技能包**

遵循 Agent Skills 开放标准的知识型技能包，收录源自真实项目的 Go 开发模式：包结构约定、go-cron 调度与重试/熔断/超时封装、Docker 客户端集成、LDAP/Active Directory 客户端模式、基于 build tag 的测试隔离策略与 Prometheus 可观测性。面向使用支持该规范的 AI 编码 agent 的开发者，通过 marketplace、skills 目录 git clone、npx、release 下载或 Composer 安装，在构建 Go 服务等场景自动触发。附带离线行为测试脚本、治理与安全文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖架构、调度、弹性、Docker、LDAP、测试、可观测性七类模式
- 兼容 Claude Code、Cursor、GitHub Copilot 等 skills 兼容 agent
- 提供 marketplace/npx/git clone/release/Composer 多种安装途径
- 自带离线测试脚本与 CI 校验工作流

## 适用场景

- 让 AI agent 按企业模式编写弹性 Go 服务与任务调度
- 用 build tags 搭建单元/集成/e2e 隔离测试体系
- 编写 Docker API 或 LDAP/AD 集成客户端时获得模式参考

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: This is an **Agent Skill** following the open standard originally developed by Anthropic and released for cross-plat
> L15: > Skills are portable packages of procedural knowledge that work across any AI agent supporting the Agent Skills sp
> L19: - **Architecture Patterns**: Package structure conventions, state mutation completeness

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/go-development-skill 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-05 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d771c8a1113e` · [字段定义](../../DATASET.md)*
