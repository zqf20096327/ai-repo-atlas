# mboss37/claude-launchpad

⭐ 10 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mboss37/claude-launchpad) · [官网](https://mboss37.github.io/claude-launchpad/) · 个人维护

**给 Claude Code/Cursor 开发者的配置评分、修复与行为验证 CLI**

面向使用 Claude Code 或 Cursor Agent 的开发者，提供 CLI 工具对编码代理配置进行评分与修复：检测技术栈后生成 CLAUDE.md/TASKS.md/BACKLOG.md 三文件结构、hooks 与权限配置，`--fix` 自动补齐缺失项，eval 在隔离沙箱中运行代理测试场景（security/conventions/workflow 三套）验证其是否遵守规则。本地运行、无 API 调用费用。可选 Memory 功能通过私有 GitHub Gist 实现跨设备记忆同步。声明已停止维护，欢迎接管。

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

- 配置评分与自动修复：未配置项目约 31%，--fix 后约 91%
- eval 在沙箱中运行代理测试场景并输出结构化结果
- 自动安装 .env 保护、force-push 拦截、自动格式化等 hooks
- 可选 Memory 经私有 GitHub Gist 跨设备同步

## 适用场景

- 给现有项目的 CLAUDE.md 配置打分并自动修复缺口
- 用测试场景验证代理是否遵守安全与工作流规则
- 在 CI 中以分数阈值拦截配置退化的提交

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L15: Launchpad scores your coding-agent config, fixes gaps with hooks and permissions, and runs scenarios to prove the a
> L21: For developers using Claude Code or Cursor Agent who want consistent results: solo devs, vibe coders, AI-first team

## 星数曲线

```mermaid
xychart-beta
    title "mboss37/claude-launchpad 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-28 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `be3bc9e6b748` · [字段定义](../../DATASET.md)*
