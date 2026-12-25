# jayahareeswarreddy/only-what-i-asked

⭐ 3 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/jayahareeswarreddy/only-what-i-asked) · 个人维护

**约束 coding agent 只改任务范围内文件的 skill + diff 检查器**

面向 coding agent 的作用域守护工具：编辑前由 agent 声明任务所需文件范围并做工作树快照，编辑后用零依赖 Python 脚本比对真实 diff，检测越界文件、顺手重构、删除注释、删除/削弱测试、遗留 legacy 标志代码等 9 类模式，要求 agent 回退或逐条说明。通过 skills.sh 安装为通用 agent skill，也为 Claude Code 提供 plugin + hooks 形式，检查器可独立作为 CLI 使用。不做事前拦截，只在编辑后检查；需要 Python 3.8+ 与 git。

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

- 编辑前快照工作树、编辑后 diff 比对，检测 9 类越界改动模式
- Claude Code plugin 形式带 hooks，可在会话结束前强制执行范围检查
- 零依赖 Python CLI，支持 --json 输出供 CI 使用
- 兼容 Claude Code/Codex/Cursor/OpenClaw 及任何读取 SKILL.md 的 agent

## 适用场景

- 让 coding agent 修一个 bug 后，自动发现并回退它顺手改的其他文件
- 检测 agent 为让测试通过而删除断言或加 skip 的行为
- 在 CI 中对 agent 提交的 diff 做作用域合规检查

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: `only-what-i-asked` is an agent skill plus a small checker. Before editing, the agent declares which files the task 
> L53: You need Python 3.8+ and git. There is nothing else to install.
> L110: 1. **`start`** stores a snapshot of your whole working tree (tracked and untracked files, minus ignored ones) as a

## 星数曲线

```mermaid
xychart-beta
    title "jayahareeswarreddy/only-what-i-asked 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c4cf775e6fb6` · [字段定义](../../DATASET.md)*
