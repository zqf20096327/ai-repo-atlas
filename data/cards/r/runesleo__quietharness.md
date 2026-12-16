# runesleo/quietharness

⭐ 716 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/runesleo/quietharness) · [官网](https://leolabs.me) · 个人维护 · 中文 README

**给一人创业者的 AI Agent 可靠执行规则与工作流集合**

QuietHarness 为 Claude Code、Codex、Cursor 用户提供一套极小的常驻行为边界模板（合计约 2,318 字节），约束 AI 编程 Agent 不覆盖未读改动、按风险验证、对不可逆动作先确认。安装器支持 dry-run、备份与回滚，写入 AGENTS.md、CLAUDE.md 或 Cursor 项目规则，不联网、不要求 API key。仓库另含离线演示工作流、任务记录示例、单 Writer 写锁与会话收尾协议；公司级调度模块分阶段开放，Windows PowerShell 安装器尚未提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1,604 字节共享 Core 模板，适配 Claude Code/Codex/Cursor 三端
- 安装器默认 dry-run 预览、写前备份、可回滚卸载，不联网不需 API key
- OPC First Workflow Preview 离线确定性实验，仅依赖 Git 与 Python 3 标准库
- 任务权威记录、单 Writer 写锁与六步会话收尾协议

## 适用场景

- 让 AI 编程 Agent 在真实项目里更可靠地完成修改并留下验证证据
- 更换 AI 编程工具时复用同一组行为边界
- 多模型协作时对同一仓库事实做串行写入与交接
- 管理长期任务的交接、验收和需要人工决策的事项

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L51: ## QuietHarness Core：可靠执行基础层
> L53: > 给你已经在使用的 AI 编程 Agent 装上一层极小、可回滚的工作边界：先看现状、保留无关改动、按风险验证、对不可逆动作先确认。
> L187: Claude Code、Codex 和 Cursor 都能获得同一组核心可靠性行为，但你只需要安装自己正在使用的客户端。Codex 直接读取 shared `AGENTS.md`，Claude Code 通过薄入口引用它；Cur

## 星数曲线

```mermaid
xychart-beta
    title "runesleo/quietharness 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-16"]
    y-axis "stars" 710 --> 717
    line [711, 713, 714, 715, 716, 716]
```

2026-11-27 711 → 2026-12-16 716（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `e7ca0b6897fd` · [字段定义](../../DATASET.md)*
