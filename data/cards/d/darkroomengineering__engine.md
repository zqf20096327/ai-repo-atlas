# darkroomengineering/engine

⭐ 59 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/darkroomengineering/engine) · 组织维护

**为 Claude Code/Codex/Antigravity 安装统一工程规范与工作流配置**

Engine 是一个配置安装器：为 Claude Code、Codex CLI 和 Google Antigravity 部署共享的工程标准、任务工作流（skill）、hooks 与安全检查。安装器保留用户已有个人配置，默认安装通用的 stack 无关 Core 层，Darkroom 工作栈用户可用 --darkroom 启用 studio 层。工作流覆盖探索、修复、构建、评审、验证、合并、交接等环节，大任务会拆分给后台 focused agents。支持 npx/curl/PowerShell/git clone 安装、状态检查与回滚。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为 Claude Code、Codex CLI、Google Antigravity 三种工具统一安装配置
- 带证明门（proof gates）：发布前需通过真实构建与测试
- 大任务自动拆分给 explore/implement/test/review/security 等后台 agents
- 提供 /handoff 会话状态保存与恢复、/rollback 卸载回滚

## 适用场景

- 团队想让 Claude Code 会话遵循统一的工作流与检查清单
- 需要让 AI 代码修改先复现问题、命名原因再修复
- 跨机器保持相同的工程规范与"完成"标准

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Engine gives Claude Code, Codex, and Google Antigravity shared engineering
> L4: standards, task workflows, safety checks, and proof gates. One installer applies the setup
> L23: Install and authenticate the products you use. Engine configures

## 星数曲线

```mermaid
xychart-beta
    title "darkroomengineering/engine 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-17", "2026-12-18", "2026-12-26", "2026-12-28"]
    y-axis "stars" 56 --> 60
    line [58, 57, 58, 59, 59]
```

2026-12-13 58 → 2026-12-28 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c9874a870a40` · [字段定义](../../DATASET.md)*
