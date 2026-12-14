# karamage/cc-harness-studio

⭐ 22 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/karamage/cc-harness-studio) · [官网](https://karamage.github.io/cc-harness-studio/) · 个人维护 · 中文 README

**为 Claude Code 用户提供可视化设计、仿真与验证 AI harness 的桌面工作室**

读取仓库中分散的 AGENTS.md、CLAUDE.md、skills、hooks、.mcp.json 等文件，解析为统一的 Unified Harness Graph IR，提供拓扑画布、循环工作流编辑、上下文 token 预算仿真、沙箱 hook 测试台与软规则到 shell hook 的编译器。所有编译结果回写为 Git 原生文件，静态诊断与仿真 100% 本地离线运行；仅可选的 AI 审计/协同设计任务需要 claude CLI。提供 macOS 原生 .app、本地 Web 服务与无头 CI CLI 三种运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 泳道拓扑画布：拖拽接线并实时高亮断链、孤儿技能、过权限代理等问题
- 上下文栈仿真器输出精确 token 预算瀑布与加载顺序
- 软规则编译器将自然语言禁令编译为确定性 shell hook
- 6 阶段 hook 生命周期流水线与沙箱测试台（exit 0/exit 2 判定）

## 适用场景

- 为 Claude Code 仓库可视化设计与接装 agent、skill 与 MCP 依赖
- 在自主循环上线前仿真上下文 token 预算并测试 hook 护栏
- 将 AGENTS.md 中的自然语言规则编译为可执行 hook 强制执行

## 场景标签

 · 领域:AI agent 开发工具

## 证据(README 行号)

> L11:  It parses your repository's Markdown, JSON, and scripts into a single Unified Harness Graph IR so you can visually
> L44: **CC Harness Studio** reads all of those scattered repository assets into a single **Unified Harness Graph IR** (`h

## 星数曲线

```mermaid
xychart-beta
    title "karamage/cc-harness-studio 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-14"]
    y-axis "stars" 2 --> 23
    line [3, 11, 17, 18, 19, 20, 22, 22]
```

2026-11-29 3 → 2026-12-14 22（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d292e459c8dc` · [字段定义](../../DATASET.md)*
