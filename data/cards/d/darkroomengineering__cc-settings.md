# darkroomengineering/cc-settings

⭐ 56 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/darkroomengineering/cc-settings) · 组织维护

**给 Claude Code/Codex 安装 Darkroom 团队工作流与安全配置**

以配置分发形式存在：通过 npx/curl/PowerShell 安装器把 Darkroom 工程团队的 agents、skills、hooks 与设置写入 Claude Code 和 Codex CLI 的用户作用域配置，不替换其未管理的个人配置。内置 explore/fix/build/review/land 等技能，按自然语言匹配工作流；后台聚焦 agents（探索、实现、测试、评审、安全）处理跨文件任务；权限规则与 hook 拦截破坏性命令；支持 --light 精简档、回滚、健康检查与 macOS 定时自动更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- npx/curl/PowerShell 一条命令安装，支持 --light 精简档与回滚
- skills/agents/hooks 三类配置：/fix、/dr-review、/proof-of-work、/land 等工作流
- 权限规则拒绝 git push --force，hook 在执行前拦截 rm -rf 等破坏性命令
- 通过 /handoff、/share-learning、/harvest、/retro 沉淀团队知识与周回顾

## 适用场景

- 新成员机器上快速对齐团队工程规范与工作流
- 让 Claude Code 修改前先复现、推送前跑真实构建与测试
- 在多个 worktree 间共享后台 dev server（process-lease 脚本）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: cc-settings gives Claude Code and Codex the Darkroom engineering team's standards, task workflows,
> L19: Install and authenticate Claude Code,
> L100: You do not need to memorize commands. Describe the outcome in plain language and cc-settings picks

## 星数曲线

```mermaid
xychart-beta
    title "darkroomengineering/cc-settings 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-12", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-30", "2026-12-02", "2026-12-07"]
    y-axis "stars" 51 --> 58
    line [52, 53, 54, 55, 56, 57, 56, 56]
```

2026-11-07 52 → 2026-12-07 56（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `bf559c81d97b` · [字段定义](../../DATASET.md)*
