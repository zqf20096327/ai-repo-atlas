# RoyAbra27/cc-jig

⭐ 3 · Shell · MIT · 推送 2026-12-24 · [GitHub](https://github.com/RoyAbra27/cc-jig) · 个人维护

**把对 Claude Code 的纠正固化为强制规则的 harness**

安装在 ~/.claude 的一套 Claude Code 配置：将重复纠正升级为 CLAUDE.md 规则并由 hooks 强制执行，包含 guard 脚本（拦截破坏性命令、密钥泄露）、技能、agents、命令、mods 与状态栏。提供 curl 安装脚本、bootstrap 交互配置、update.sh 与 --uninstall，保留用户登录/历史并合并 settings.json。需 git 与 Claude Code 2.1.341+，第三方技能需 Node 22.20+。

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

- 纠正→规则→hook 的升级机制，corrections.py 从 transcript 中读取纠正
- guard.sh 拦截破坏性命令、密钥泄露与超限编辑
- 内置 plan-redteam、debugging-protocol 等技能与多个 agents
- update.sh 保留用户编辑并逐键合并 settings.json，冲突时停止

## 适用场景

- 让 Claude Code 反复出现的错误操作被 hook 直接拦截
- 管理 Claude Code 的规则、技能与 hooks 配置
- 会话保存/恢复与压缩时的上下文交接

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **A Claude Code harness that turns your corrections into enforced rules.**
> L5: A repeated correction moves from chat to a `CLAUDE.md` rule to a hook that blocks it. It lives in `~/.claude` on Win

## 星数曲线

```mermaid
xychart-beta
    title "RoyAbra27/cc-jig 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ec45b77528f8` · [字段定义](../../DATASET.md)*
