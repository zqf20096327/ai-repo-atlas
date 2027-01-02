# bacharSalleh/archik

⭐ 13 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/bacharSalleh/archik) · [官网](https://www.npmjs.com/package/archik) · 个人维护

**面向开发者：用 YAML 维护架构图并供 AI agent 读取**

架构即代码工具：以纯 YAML 文件为唯一事实源，节点、边与嵌套存于一个模型文件；ELK 计算布局使 diff 保持小体积，浏览器 canvas 无状态投影。提供 CLI 脚手架、schema 校验、源码树与 import graph 的漂移检测、结构异味报告、无头 SVG 渲染、决策记录与 Git 语义合并驱动。AI 集成方面安装 Claude Code 技能与斜杠命令，并内置 stdio MCP 服务器供其他 agent 通过 CLI 查询与提交建议；每次结构变更需人工在 canvas 上批准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 YAML 架构模型，ELK 计算布局，diff 保持可读
- drift/smells/otel check 校验图与代码、生产依赖图的一致性
- Claude Code 技能 + stdio MCP 服务器，agent 仅经 CLI 读写
- 决策记录机制：每次变更写入编号 markdown，含单向门审查流程

## 适用场景

- 在 CI 中校验 PR 是否引起架构漂移并自动评论 diff
- 从已有 docker-compose 或 Mermaid 图导入生成初始模型
- 让 Claude Code 等 agent 以结构图理解系统而非猜文件名
- 团队用 owner 标注与治理约束管理服务边界

## 场景标签

 · 领域:开发者工具/架构文档

## 证据(README 行号)

> L5:  Architecture-as-code in plain YAML — validated in CI, rendered in the browser, and read directly by your AI editor.
> L18: archik keeps your architecture in **plain YAML**. You edit it with a **CLI**. A **validator** rejects drift before 
> L33: - **AI integration.** A Claude Code skill and slash commands, plus an MCP server for other agents.

## 星数曲线

```mermaid
xychart-beta
    title "bacharSalleh/archik 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-06", "2027-01-02"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-04 12 → 2027-01-02 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `2cda76ea3f4a` · [字段定义](../../DATASET.md)*
