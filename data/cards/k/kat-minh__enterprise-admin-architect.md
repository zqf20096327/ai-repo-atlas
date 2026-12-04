# kat-minh/enterprise-admin-architect

⭐ 3 · JavaScript · MIT · 推送 2026-11-25 · [GitHub](https://github.com/kat-minh/enterprise-admin-architect) · 个人维护

**给 AI 助手用的技能套件：为已有网站构建企业级后台管理系统**

一组遵循 Agent Skills（SKILL.md）布局的 agent 技能，引导 AI 助手按固定流程为已有网站构建后台/CMS：扫描代码做发现、设计架构、构建设计系统、逐模块实现、QA 验证，关键节点设审批门。输出含模块清单（带 evidence 标签）、角色×权限矩阵、设计系统与 QA 报告。原生运行于 Claude Code 插件机制，也通过指令文件或复制粘贴 bundle 支持其他 AI 工具；脚本为无依赖 Node(≥18)。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 八阶段技能套件：discovery → 架构 → 设计系统 → 模块实现 → QA 门
- 服务端 RBAC 验证与角色×权限矩阵（API 返回 403 测试）
- 自动化 UI 审计：页面×角色×设备宽度×明暗主题
- 三道审批门与模块 evidence 标签（confirmed/implied/proposed）

## 适用场景

- 为已有网站补一套带 RBAC 与审计日志的后台管理
- 让 AI 助手按审批门流程逐步搭建 admin 系统
- 对现有 admin 后台做自动化 UI 与权限审计

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L10: A suite of **agent skills** that guides an AI assistant through building a **professional, enterprise-grade admin s
> L14: The skills enforce the right order: **analyse the website → design the admin architecture → build the design system

## 星数曲线

```mermaid
xychart-beta
    title "kat-minh/enterprise-admin-architect 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `d9dc04ebdabf` · [字段定义](../../DATASET.md)*
