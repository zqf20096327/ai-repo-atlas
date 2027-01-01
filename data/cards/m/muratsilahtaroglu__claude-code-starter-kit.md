# muratsilahtaroglu/claude-code-starter-kit

⭐ 10 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/muratsilahtaroglu/claude-code-starter-kit) · 个人维护

**让 Claude Code 会话不跑偏的纪律与安全项目模板**

以 git 仓库克隆形式分发的 Claude Code 起始套件：将 HANDOVER/LESSONS/TASKS/PLAN 五个 Markdown 记忆文件写入仓库实现跨会话持久化，通过 PreCompact 快照与 SessionStart 重注入在压缩后恢复关键事实；.claude/ 层提供权限、钩子与 skills（含 bootstrap/prune、update、distill、audit 等命令），并内置四个子代理角色。文档与纪律部分（rules.md、ADR）与具体 agent 工具无关。分发只走克隆通道，marketplace/plugin 通道已在 v0.8.23 移除；单人周末项目场景官方声明不适用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仓库即持久记忆：HANDOVER/LESSONS/TASKS/PLAN 文件跨会话自动加载，压缩后从磁盘重注入
- 钩子+权限的强制层：命令级拦截、密钥不可读、push 需审批
- bootstrap 按项目裁剪模板，/keel-update 以 diff 审批方式更新
- 无向量库与外部记忆服务，仅用可 grep 的 Markdown

## 适用场景

- 多人团队通过 git 共享项目记忆与决策记录
- 长期多会话项目中防止上下文压缩导致的信息丢失
- 为 AI 辅助开发流程加上权限与钩子级安全约束

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L10: **Requires:** Claude Code. The `.claude/` layer (permissions, hooks,
> L30: The kit ships as a **clone, not a plugin** — everything (the `/keel-*` skills, the `researcher` ·

## 星数曲线

```mermaid
xychart-beta
    title "muratsilahtaroglu/claude-code-starter-kit 星数(近 2 点)"
    x-axis ["2026-12-27", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-27 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d6ff936e1dbc` · [字段定义](../../DATASET.md)*
