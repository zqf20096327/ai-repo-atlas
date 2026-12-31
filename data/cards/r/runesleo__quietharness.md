# runesleo/quietharness

⭐ 718 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/runesleo/quietharness) · [官网](https://leolabs.me) · 个人维护 · 中文 README

**AI 一人公司操作系统：给编程 Agent 加可靠执行边界**

为使用 Claude Code、Codex 或 Cursor 的单人开发者提供一套工作流与执行规则体系：Core 部分以约 1.6KB 模板写入客户端常驻配置，规定按风险验证、不可逆动作先确认、不装作读过文件等行为边界；另含 OPC First Workflow 离线实验（仅依赖 Git 与 Python 3 标准库，无需 API Key）、任务记录结构、单 Writer 写锁协议、会话收尾协议，以及聊天记录导出、注意力入口等实验模块。安装器支持 dry-run、备份与回滚。完整公司级调度与商业运营分阶段开放，当前未提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三端共享 Core 模板合计 2,318 字节，任选一个客户端即可安装
- 安装器默认 dry-run 预览，覆盖文件前自动创建带时间戳备份，支持回滚
- OPC First Workflow 为确定性离线实验，无需 API Key、账户或网络请求
- 任务系统要求 artifact、validation 与 Owner writeback 作为持久状态依据

## 适用场景

- 让 AI 编程 Agent 在改动文件后按风险运行验证再交付
- 防止 Agent 在删除、发布、生产变更等不可逆动作前不确认
- 在 Claude Code、Codex、Cursor 之间切换时保留同一组行为边界
- 管理多任务并行时的写锁与人工验收交接

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: |让 Claude Code、Codex 或 Cursor 更可靠地完成任务|Core：隔离试用|可独立安装|
> L53: > 给你已经在使用的 AI 编程 Agent 装上一层极小、可回滚的工作边界：先看现状、保留无关改动、按风险验证、对不可逆动作先确认。
> L187: Claude Code、Codex 和 Cursor 都能获得同一组核心可靠性行为，但你只需要安装自己正在使用的客户端。Codex 直接读取 shared `AGENTS.md`，Claude Code 通过薄入口引用它；Cur

## 星数曲线

```mermaid
xychart-beta
    title "runesleo/quietharness 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-07", "2026-12-18", "2026-12-19", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 713 --> 719
    line [714, 715, 716, 717, 718, 717, 718, 718]
```

2026-12-02 714 → 2026-12-31 718（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `466b9f69d88f` · [字段定义](../../DATASET.md)*
