# openreachtech/hora-boilerplate

⭐ 64 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/openreachtech/hora-boilerplate) · [官网](https://openreach.tech/#hora) · 组织维护

**以规格驱动、由 Claude Code 技能逐特性构建 Web 应用的模板仓库**

由 Open Reach Tech 提供的项目模板：外层仓库只持有规格文件（specs/）与 /hora 技能，npm install 后由 @openreachtech/hora 及四个技能包写入 .claude/，再克隆 renchan 后端与 furo-boilerplate-nuxt 前端样板到内层仓库并实现代码。工作按特性推进，每个特性经过规格、后端、前端、验收共十八个检查点；/hora-spec 通过七阶段对话逐节征求用户批准写出规格，/hora 可重入，遇到规格未决事项会停下提问并将问题写入 .hora/questions/。要求 Node >=20.19.0、POSIX shell，Windows 需在 WSL 2 内运行。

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

- /hora-spec 七阶段对话式写规格，逐节经用户批准后落盘
- 按特性推进的十八检查点流程（规格→后端→前端→验收）
- /hora 可重入，运行中断处续接，未决事项写入 .hora/questions/
- 多仓库嵌套结构：外层持规格，内层克隆后端/前端样板

## 适用场景

- 从一份需求说明（邮件/工单/要点）出发规格化并实现一个 Web 应用
- 将 /hora 工具链采用到已有的 renchan / furo 项目上
- 团队按规格驱动方式让 AI 分特性实施并验收代码

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: A template repository for building an application from a spec, driven by the `/hora` Claude Code skill.
> L11: A project built from this template is made of several git repositories, nested inside one another. The outer reposi
> L82: **Either way, run `npm install` in the new repository before `/hora`. Without it there is no `/hora` to run.** This

## 星数曲线

```mermaid
xychart-beta
    title "openreachtech/hora-boilerplate 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-07", "2026-12-23"]
    y-axis "stars" 61 --> 65
    line [62, 63, 64, 64]
```

2026-11-24 62 → 2026-12-23 64（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d40123662167` · [字段定义](../../DATASET.md)*
