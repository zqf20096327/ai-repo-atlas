# lufox-digital/go-development-skill

⭐ 15 · Shell · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/lufox-digital/go-development-skill) · 组织维护

**给 AI 编码代理加载企业级 Go 开发模式知识的技能包**

遵循 Agent Skills 开放标准的技能包，将真实项目中提炼的 Go 开发流程知识打包供 AI 代理加载：涵盖包结构约定、go-cron 定时任务（重试/熔断/超时包装器、FakeClock 测试）、Docker 客户端集成、LDAP/Active Directory 对接、build tags 测试隔离与 Prometheus 可观测性。通过 Claude Code 插件市场、skills 目录、npx skills、Release 包或 Composer 等多种方式安装，兼容 Claude Code、Cursor、GitHub Copilot 等支持该规范的代理。仓库另含 bash 行为测试与组织治理/安全策略文档。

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

- 遵循 Anthropic 发起的 Agent Skills 开放规范，可跨代理平台使用
- 收录 go-cron 定时任务的韧性模式与 FakeClock 确定性测试方法
- 提供五种安装途径：marketplace、skills 目录、npx、Release、Composer
- 仓库自带离线 bash 测试与 evals 定义，CI 校验技能结构

## 适用场景

- 在 Claude Code/Cursor 里写 Go 服务时自动加载韧性设计模式
- 让 AI 代理协助实现带重试与熔断的定时任务调度器
- 用 build tags 隔离方式搭建 Go 单元/集成/e2e 测试套件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: This is an **Agent Skill** following the open standard originally developed by Anthropic and released for cross-plat
> L15: > Skills are portable packages of procedural knowledge that work across any AI agent supporting the Agent Skills sp
> L19: - **Architecture Patterns**: Package structure conventions, state mutation completeness

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/go-development-skill 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-11"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-05 15 → 2026-12-11 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `8a66a55e1dec` · [字段定义](../../DATASET.md)*
