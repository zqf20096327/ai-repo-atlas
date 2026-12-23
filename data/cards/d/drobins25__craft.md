# drobins25/craft

⭐ 86 · Shell · MIT · 推送 2026-12-22 · [GitHub](https://github.com/drobins25/craft) · [官网](https://darinbuilds.com/projects/craft-platform) · 个人维护

**面向 Claude Code 用户的插件：先问产品问题再规划、构建并测试功能**

以 Claude Code 插件形式安装的编码工作流工具：先向用户提出产品层面的问题并自行处理技术细节，将功能规划为 story 后构建与测试；在用户批准前，代码库保持只读，Claude 的 Write/Edit 工具被门控，Shell 命令不受门控。提供 /craft:annotate 在运行中的页面上打点修改、/craft:mockup 三选一的 mockup 流程、决策记忆、设计 token 化的 taste engine、自动记录 bug 的 QA，以及跨会话的 notebook 项目记忆。通过 plugin marketplace 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Write Gate：用户批准前代码库只读，Claude 文件编辑工具被门控
- /craft:annotate 在打开的页面上打点评论并实时生效
- Decision Memory 与 Taste Engine：决策与设计 token 沉淀到后续构建
- Notebook：ideas/todos/notes 三类跨会话项目记忆

## 适用场景

- 在浏览器中直接指着页面提出界面修改意见
- 让功能按先规划、后构建、再测试的流程推进
- 沉淀设计决策与偏好供后续功能复用
- QA 结果自动归档为 bug 记录

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L25: Craft is a Claude Code plugin that asks you the product questions and works out the technical ones. Features get pl
> L34: claude plugin marketplace add drobins25/craft

## 星数曲线

```mermaid
xychart-beta
    title "drobins25/craft 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-23"]
    y-axis "stars" 73 --> 87
    line [74, 81, 85, 86, 86]
```

2026-11-24 74 → 2026-12-23 86（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `e4484f6e34c8` · [字段定义](../../DATASET.md)*
