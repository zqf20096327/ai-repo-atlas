# wednesday-solutions/alfred

⭐ 191 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/wednesday-solutions/alfred) · [官网](https://www.wednesday.is/mcp/?utm_source=github&utm_medium=alfred-repo) · 组织维护

**为 Claude Code/Codex/Cursor 等 60+ 编码 agent 提供测试与交付 playbook**

Wednesday Solutions 发布的开源 agent 技能集合：包含 15 个 MIT 许可的 playbook（skill 文件），编码 agent 在执行改动前读取，按流程做真实界面测试、影响面映射、风险评分与合并前审查，覆盖代码审查、回归防护、旧代码改造三类场景。通过 npx skills、Claude Code/Codex 插件、安装脚本或 MCP 连接方式接入；另有付费 Pro 订阅提供 176+ 个额外 playbook。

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

- 15 个 MIT 许可的 playbook 以文件形式分发，兼容 60+ 编码 agent
- 提供 MCP 连接（claude mcp add / codex mcp add / Cursor MCP 配置）
- test-like-a-user 通过操作真实界面做测试，不使用自身代码的 mock
- see-what-a-change-breaks 依赖分析并按风险评分暂停等待确认

## 适用场景

- 让编码 agent 在合并前回答并修复所有 review 评论
- 为没有测试的旧代码补齐并通过测试
- 改前查看一次改动会波及哪些文件

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: Each playbook is a short file your agent reads before it starts, so it tests every change in your real app and chec
> L21: Alfred is open core. The 15 playbooks in this repo are free forever and yours to keep. Alfred Pro gets you every pa

## 星数曲线

```mermaid
xychart-beta
    title "wednesday-solutions/alfred 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 188 --> 193
    line [189, 191, 192, 191, 190, 191]
```

2026-12-03 189 → 2026-12-18 191（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `acf27547bd6d` · [字段定义](../../DATASET.md)*
