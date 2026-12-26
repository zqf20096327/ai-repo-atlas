# griddynamics/rosetta

⭐ 387 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/griddynamics/rosetta) · [官网](https://griddynamics.github.io/rosetta/) · 组织维护

**为 AI 编码代理加载团队共享工程规范与工作流的治理框架**

以插件形式嵌入既有 AI 编码工具（Claude Code、Cursor、Copilot、Codex 等）的治理与上下文框架：把团队的共享指令、架构约定、技能与工作流在每次会话中加载给代理。核心机制为三要素——route（按任务规模选择轻量或完整流程）、tools（可单独调用的技能）、gates（需用户明确批准句的检查点）。所有内容以 Git 版本管理，可在企业自有边界内运行；不向外部服务器传输代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- route/tools/gates 三机制：工作流分阶段、技能按需调用、显式批准门
- 支持 Claude Code、Cursor、Copilot、Codex、Antigravity、OpenCode 等多种工具
- 内容 Git 版本化，可完全在企业自有边界内运行，无代码外传
- 自动将请求归类到十五种请求类型并匹配对应工作流

## 适用场景

- 让团队共享同一套工程规范而非各自维护提示词
- 大型特性开发中在设计、计划、实现各阶段设置人工批准点
- 在既有 AI 编码工具中引入可复用的技能与工作流

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L14: That's why we built Rosetta — open-source engineering governance and context for AI coding agents. It's not another
> L22: Rosetta gives your agent a **route**, **tools** and **gates**.
> L26: - **Gates.** Points where you decide. The agent stops until you reply with an explicit approval sentence; "ok" is n

## 星数曲线

```mermaid
xychart-beta
    title "griddynamics/rosetta 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 380 --> 388
    line [381, 382, 383, 384, 385, 386, 385, 386, 387, 387]
```

2026-11-27 381 → 2026-12-26 387（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `76676874c3a6` · [字段定义](../../DATASET.md)*
