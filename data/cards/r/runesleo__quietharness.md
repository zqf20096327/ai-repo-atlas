# runesleo/quietharness

⭐ 718 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/runesleo/quietharness) · [官网](https://leolabs.me) · 个人维护 · 中文 README

**给 AI 编程 Agent 加可靠边界的开源工作流与工具集**

面向一人公司（OPC）场景的开源体系：核心是一份 1,604 字节的共享行为规则（Core），可安装进 Claude Code、Codex 或 Cursor，为 AI 编程 Agent 提供隔离试用、dry-run、备份回滚、按风险验证等可靠性边界；另有任务记录、单 Writer 写锁、会话收尾协议与离线工作流示例。安装脚本不联网、不需 API key，仅写入配置模板文件；Windows 安装器尚未提供。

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

- 1,604 字节共享 Core，三端客户端各用适配模板（合计 2,318 字节）
- 安装器默认 dry-run 预览，--apply 才写入，覆盖前自动备份
- per-task 权威记录与 writer lock 协议管理多 Agent 协作
- 离线工作流示例只需 Git 和 Python 3 标准库，无需 API Key

## 适用场景

- 让 Claude Code/Codex/Cursor 在真实项目里更规范地执行任务
- 多 Agent 并行工作时避免同仓双写冲突
- 长对话结束后把关键状态归档为文件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L53: > 给你已经在使用的 AI 编程 Agent 装上一层极小、可回滚的工作边界：先看现状、保留无关改动、按风险验证、对不可逆动作先确认。
> L57: QuietHarness 不会给每个请求套一层仪式，也不是要求你复制我的私人系统。它把我长期使用后仍值得保留的行为压缩成 1,604 字节共享 Core，并提供 dry-run、备份、隔离测试和可逆安装。
> L187: Claude Code、Codex 和 Cursor 都能获得同一组核心可靠性行为，但你只需要安装自己正在使用的客户端。Codex 直接读取 shared `AGENTS.md`，Claude Code 通过薄入口引用它；Cur

## 星数曲线

```mermaid
xychart-beta
    title "runesleo/quietharness 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 710 --> 719
    line [711, 713, 714, 715, 716, 717, 718, 718]
```

2026-11-27 711 → 2026-12-24 718（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2f67c46bd5ee` · [字段定义](../../DATASET.md)*
