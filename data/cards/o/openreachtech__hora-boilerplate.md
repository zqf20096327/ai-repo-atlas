# openreachtech/hora-boilerplate

⭐ 64 · JavaScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/openreachtech/hora-boilerplate) · [官网](https://openreach.tech/#hora) · 组织维护

**以规格驱动的 web 应用样板：用 Claude Code 技能逐特性构建**

来自 Open Reach Tech 的模板仓库：外层仓库只持有规格与 /hora 技能，不含应用代码；/hora 从 renchan 与 furo-boilerplate-nuxt 克隆后端与前端子仓库，按规格实现应用。关键机制：每个特性经过 18 个检查点（规格→后端→前端→验收）逐个推进；/hora-spec 以七阶段对话逐节征求确认；/hora 可重入，规格悬而未决时停下写入 .hora/questions/。运行需 Claude Code、Node ≥20.19、POSIX shell；Windows 建议在 WSL 2 内使用。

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

- 规格驱动：/hora-spec 七阶段对话逐节确认后写入规格
- 逐特性推进 18 个检查点，验收通过才进入下一特性
- /hora 可重入，中断处继续，问题写入 .hora/questions/
- npm install 后置钩子将技能装配到 .claude/ 并解析技术栈

## 适用场景

- 从一份需求出发让 AI 按规格逐特性实现 web 应用
- 在已有 renchan/furo 项目上反向生成规格并补齐实现
- 用对话式规格编写替代手工撰写 spec 文档

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A template repository for building an application from a spec, driven by the `/hora` Claude Code skill.
> L11: A project built from this template is made of several git repositories, nested inside one another. The outer reposi

## 星数曲线

```mermaid
xychart-beta
    title "openreachtech/hora-boilerplate 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-07", "2026-12-24"]
    y-axis "stars" 61 --> 65
    line [62, 63, 64, 64]
```

2026-11-25 62 → 2026-12-24 64（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `875fc0c2ab93` · [字段定义](../../DATASET.md)*
