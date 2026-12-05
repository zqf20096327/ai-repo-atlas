# runesleo/quietharness

⭐ 715 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/runesleo/quietharness) · [官网](https://leolabs.me) · 个人维护 · 中文 README

**为独立开发者提供 AI 一人公司工作流与编程 Agent 可靠性边界**

开源的 AI 一人公司（OPC）体系仓库，主干是 QuietHarness Core：为 Claude Code、Codex 或 Cursor 安装一组约 1.6KB 的共享行为边界模板（AGENTS.md/CLAUDE.md/.mdc），覆盖保留无关改动、按风险验证、不可逆动作先确认等规则，支持 dry-run、备份与回滚。另含 OPC First Workflow Preview 离线实验（仅需 Git 和 Python 3 标准库，无需 API Key）、任务记录结构、单 Writer 写锁与会话收尾协议，公司级调度模块分阶段开放。Windows 安装器尚未提供。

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

- 1,604 字节共享 Core 模板，Claude Code/Codex/Cursor 三端任选其一安装
- 安装器默认 dry-run 预览、覆盖前自动备份、可逆卸载
- OPC First Workflow Preview 离线确定性实验，无需 API Key 与网络
- 任务状态记录、writer lock、会话收尾等协作结构文档与示例

## 适用场景

- 给正在使用的 AI 编程 Agent 加上不覆盖改动、先跑测试的工作边界
- 更换编程 Agent 时复用同一套行为规则
- 参考一人公司业务线与任务系统的组织结构

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L49: > 给你已经在使用的 AI 编程 Agent 装上一层极小、可回滚的工作边界：先看现状、保留无关改动、按风险验证、对不可逆动作先确认。
> L183: Claude Code、Codex 和 Cursor 都能获得同一组核心可靠性行为，但你只需要安装自己正在使用的客户端。Codex 直接读取 shared `AGENTS.md`，Claude Code 通过薄入口引用它；Cur

## 星数曲线

```mermaid
xychart-beta
    title "runesleo/quietharness 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 710 --> 716
    line [711, 713, 714, 715, 715]
```

2026-11-27 711 → 2026-12-05 715（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `fdd37cf11900` · [字段定义](../../DATASET.md)*
