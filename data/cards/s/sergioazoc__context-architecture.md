# sergioazoc/context-architecture

⭐ 13 · TypeScript · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/sergioazoc/context-architecture) · [官网](https://context-architecture.dev/) · 个人维护 · 中文 README

**面向 AI 编码代理的仓库结构规范站点，附可安装的 agent skill**

这是 Context Architecture 规范的权威发布站点：定义一套软件架构方法，让仓库对编写代码的 agent 与对代码负责的人都可读，并以机制约束声明的真实性。站点本身为预渲染静态站，每个页面同时提供排版视图与人读的 Markdown（agent view）。提供 `npx skills add` 一条命令将 skill 安装进 Claude Code、Cursor、Codex、Copilot 等工具，或直接复制 SKILL.md。该仓库自身按此规范组织，并附开发、构建、部署与表单运行说明。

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

- 一人读/agent 读双视图，同一 .md 源生成
- npx skills add 一条命令安装 agent skill，支持 Claude Code/Cursor/Codex/Copilot
- 约定机器校验：oxlint 插件检查 CSS 规范，vitest 绑定仓库自述
- 全站静态预渲染，无 JavaScript 依赖即可被爬虫与 LLM 读取

## 适用场景

- 让 AI 编码工具按规范读懂我的仓库结构与约束
- 为新仓库或既有仓库引入 Context Architecture 规范
- 阅读该仓库作为规范方法的实际案例

## 场景标签

 · 领域:软件工程/规范与方法论

## 证据(README 行号)

> L15: A small, dense, prerendered specification site. Not a product landing page. It reads as an RFC:
> L31: - Install the agent skill into your tool with one command, `npx skills add sergioazoc/context-architecture`

## 星数曲线

```mermaid
xychart-beta
    title "sergioazoc/context-architecture 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-19", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-12-04 11 → 2027-01-02 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b48ce8b7b6e5` · [字段定义](../../DATASET.md)*
