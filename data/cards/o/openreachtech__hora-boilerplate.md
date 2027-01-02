# openreachtech/hora-boilerplate

⭐ 64 · JavaScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/openreachtech/hora-boilerplate) · [官网](https://openreach.tech/#hora) · 组织维护

**以 Claude Code 技能按规格逐功能构建 web 应用的模板仓库**

由 Open Reach Tech 维护的模板仓库：外层仓库只承载规格（specs/）与 /hora 技能，应用代码由 /hora 从 renchan（后端）与 furo-boilerplate-nuxt（前端）两个子仓库克隆后实现。工作按功能推进，每个功能经过规格、后端、前端、验收共 18 个检查点；/hora 可重入，规格未决处停下询问。/hora-spec 通过七个阶段的对话与用户共同撰写规格，npm install 的 postinstall 钩子将技能包安置到 .claude/。要求 Claude Code、Node.js ≥20.19.0 与 POSIX shell，Windows 需在 WSL 2 中运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按功能逐个推进的 18 检查点流程（规格→后端→前端→验收）
- /hora-spec 七阶段对话式规格撰写，每节经用户批准后写入
- /hora 可重入：自动判断进度续跑，未决问题写入 .hora/questions/
- 嵌套多 git 仓库结构：外层持规格，内层为后端与前端模板

## 适用场景

- 从一份需求描述出发生成完整的 Nuxt + 后端 web 应用
- 在已有 renchan/furo 项目上按 as-built 或 to-spec 方式采纳规格流程
- 以对话方式与 AI 共同撰写并逐节确认版本规格

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A template repository for building an application from a spec, driven by the `/hora` Claude Code skill.
> L82: **Either way, run `npm install` in the new repository before `/hora`. Without it there is no `/hora` to run.** This

## 星数曲线

```mermaid
xychart-beta
    title "openreachtech/hora-boilerplate 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-07", "2027-01-02"]
    y-axis "stars" 62 --> 65
    line [63, 64, 64]
```

2026-12-03 63 → 2027-01-02 64（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `dbddaea087c1` · [字段定义](../../DATASET.md)*
