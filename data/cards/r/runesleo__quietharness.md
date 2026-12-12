# runesleo/quietharness

⭐ 716 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/runesleo/quietharness) · [官网](https://leolabs.me) · 个人维护 · 中文 README

**给 AI 编程 Agent 加可靠性边界的个人工作流工具集**

面向一人公司运营者的开源体系：QuietHarness Core 以约 1,604 字节的共享规则模板为 Claude Code、Codex 或 Cursor 提供可回滚的工作边界（保留无关改动、按风险验证、不可逆动作先确认），配合 dry-run、备份与隔离试用安装器；外围包含 OPC First Workflow 离线实验、任务记录结构、单 Writer 写锁与会话收尾协议等可选层。不提供任务数据库、后台调度或团队编排，公司级模块分阶段开放。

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

- 一套共享 Core 模板支持 Claude Code、Codex、Cursor 三端安装
- 安装器提供 dry-run、时间戳备份与回滚，不联网、不需要 API key
- OPC First Workflow 演示仅需 Git 与 Python 3 标准库的离线确定性实验
- 提供任务记录结构、单 Writer 写锁与会话收尾协议等可选扩展

## 适用场景

- 让 AI 编程 Agent 在改动文件前检查现状并按风险验证
- 给 Claude Code / Codex / Cursor 套一层可回滚的常驻行为边界
- 管理多 Agent 并行研究、串行写入同一仓库事实面
- 从机会信号离线生成研究简报与待审内容做流程试验

## 场景标签

`编码 Agent` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L19: |让 Claude Code、Codex 或 Cursor 更可靠地完成任务|Core：隔离试用|可独立安装|
> L49: ## QuietHarness Core：可靠执行基础层
> L55: QuietHarness 不会给每个请求套一层仪式，也不是要求你复制我的私人系统。它把我长期使用后仍值得保留的行为压缩成 1,604 字节共享 Core，并提供 dry-run、备份、隔离测试和可逆安装。

## 星数曲线

```mermaid
xychart-beta
    title "runesleo/quietharness 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-12"]
    y-axis "stars" 710 --> 717
    line [711, 713, 714, 715, 716, 716]
```

2026-11-27 711 → 2026-12-12 716（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2b6abfff80ed` · [字段定义](../../DATASET.md)*
