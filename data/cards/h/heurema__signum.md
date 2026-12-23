# heurema/signum

⭐ 18 · Shell · MIT · 推送 2026-11-26 · [GitHub](https://github.com/heurema/signum) · 个人维护

**Codex 插件：跨会话保留项目决策并转化为可验证契约**

Signum 是 OpenAI Codex 的插件，将对话中达成一致的决策记录到项目目录的日志文件（.signum/state.json、delivery.json），使新会话可读取既有决策及其来源。对较大变更，它生成带文件边界与检查项的契约，由用户审阅并决定是否接受。核心运行于 POSIX 与 Python 3.9+，仅用标准库；通过 Codex 插件市场安装，可选 Rust 工作流扩展（需 Rust 1.85+）。早期含 Claude 命令的版本存档于 archive/v1。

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

- 决策与来源持久化于项目目录，新会话可查询
- 变更契约定界文件范围并附带检查项，需用户确认接受
- 经 codex plugin marketplace 安装，提供桌面端设置流程
- 核心仅依赖 Python 3.9+ 标准库，POSIX 运行

## 适用场景

- 在多个 Codex 会话间延续项目的决策记录
- 让大改动先经契约与检查再由我确认接受
- 迁移项目时保留决策日志与验收证据

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: Signum keeps project decisions in the project. Agree on a rule in one Codex chat, then open another in the same fold
> L7: For a substantial change, Signum carries that decision into a contract with a file boundary and a check. You review 

## 星数曲线

```mermaid
xychart-beta
    title "heurema/signum 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-24 18 → 2026-12-23 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `fefc87987416` · [字段定义](../../DATASET.md)*
