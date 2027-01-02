# jquatier/squinch

⭐ 12 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/jquatier/squinch) · [官网](https://squinch.cc) · 个人维护

**给 AI 编码 agent 的架构图技能：从描述生成可缩放图**

Squinch 是一个面向 AI 编码 agent 的技能包：用户用一段文字描述系统，agent 编写 .squinch 模型文件，squinch check 校验并给出可执行的修改提示，squinch render 渲染为 SVG、PNG 或可交互缩放的 HTML。支持 C4 风格的多层级缩放、1519 个真实云厂商图标、表结构与关系标记、自动布局与人工覆写、squinch diff 审查、CI 自动重渲染。通过 npm 安装，需要 Node ≥ 22，目前为 Pre-alpha 阶段，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 1,519 个 AWS、Azure、Google Cloud、Kubernetes 真实厂商图标
- 单一模型派生多个视图：全局、服务内部、过滤视图，缩放不产生第二份图
- 导出 SVG、PNG 或无需服务器与网络的交互式 HTML
- GitHub Action 在每次 push 时重渲染，图与代码漂移即构建失败

## 适用场景

- 让编码 agent 根据系统描述生成架构图并纳入代码评审
- 在 README 中维护与代码同步、不会过期的架构图
- 从一份 C4 模型生成 System Context 与 Container 多层级视图

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: Squinch is a skill for AI coding agents: describe the system in a paragraph and
> L159: - **LLMs write it fluently.** Give your coding agent the bundled

## 星数曲线

```mermaid
xychart-beta
    title "jquatier/squinch 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-23 10 → 2027-01-02 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2fb81b89c608` · [字段定义](../../DATASET.md)*
