# constructorfabric/gears-frontx

⭐ 30 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/constructorfabric/gears-frontx) · [官网](https://cyberfabric.org) · 组织维护

**面向开发者的 AI 驱动前端项目脚手架生态**

FrontX（Gears 的一部分）是为 AI 编码代理构建前端项目设计的生态：由微前端运行时与类型系统、frontx CLI、AI 工具框架三部分组成。模板定义项目形态，CLI 管理模板的安装、组装、校验与可审查升级，AI 工具为 agent 提供技能与生态知识。核心框架与 UI 框架无关，模板单独存放于另一仓库。服务对象为 Template Developers 与 Project Developers 两类开发者。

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

- frontx CLI 覆盖模板安装、组装、校验、独立升级全生命周期
- 微前端运行时按需加载并做类型校验，UI 框架无关
- AI 工具框架为 agent 提供技能、工作流与自动激活的模板扩展
- 模板升级以可审查变更集形式落地，支持非破坏性回滚

## 适用场景

- 让 AI 代理从一句话脚手架开始搭建并持续扩展 SaaS 前端
- 多团队独立开发屏幕包并在运行时组装成产品
- 为模板捆绑专属 AI 能力供代理自动发现使用

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: **FrontX** (part of Gears) is an **ecosystem for AI-driven creation of frontend projects**. It gives AI agents stabl
> L107: Equips **AI agents with ecosystem-wide capabilities** and lets templates
> L137: - **The ecosystem**, this repository: the microfrontend runtime and type system, the API layer, the `frontx` CLI, 

## 星数曲线

```mermaid
xychart-beta
    title "constructorfabric/gears-frontx 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-11-27", "2026-12-24"]
    y-axis "stars" 29 --> 32
    line [31, 30, 30]
```

2026-11-11 31 → 2026-12-24 30（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6f7de4c2aca6` · [字段定义](../../DATASET.md)*
