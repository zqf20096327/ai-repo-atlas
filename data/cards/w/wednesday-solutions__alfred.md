# wednesday-solutions/alfred

⭐ 192 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/wednesday-solutions/alfred) · [官网](https://www.wednesday.is/mcp/?utm_source=github&utm_medium=alfred-repo) · 组织维护

**给 Claude Code 等 60+ 编码 agent 用的 15 个免费技能/流程包**

Wednesday Solutions 开源的 MIT 许可技能集：以文件形式提供的 playbook，编码 agent 在执行前读取，覆盖代码评审、用户路径测试、旧代码变更风险映射等 15 个技能（safe-to-merge、test-like-a-user、see-what-a-change-breaks 等）。通过 npx skills add、curl 安装脚本或 Claude Code/Codex 插件市场安装；另提供 MCP 连接方式接入官方托管的 Alfred 服务，以及 $19 买断的 open core 付费层（Pro playbook 在私有 pro submodule）。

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

- 15 个 MIT 许可的 playbook 以文件形式交付，可在 60+ 编码 agent 中使用
- 提供 Claude MCP、Codex MCP、插件市场、npx、curl 脚本等多种安装/接入方式
- open core 模式：付费 Pro playbook 位于私有 pro submodule，由连接的 Alfred 运行
- 技能间可互相调用（alfred-review/alfred-testing/alfred-codebase 三组插件）

## 适用场景

- 让编码 agent 在合并前回应并修复每条评审意见
- 变更前查看会破坏哪些依赖文件并按风险暂停确认
- 对无测试的旧代码补测试、按真实用户操作路径做端到端检查

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: Each playbook is a short file your agent reads before it starts, so it tests every change in your real app and chec
> L21: Alfred is open core. The 15 playbooks in this repo are free forever and yours to keep. Alfred Pro gets you every pa
> L39: claude mcp add --transport http alfred https://www.wednesday.is/api/mcp

## 星数曲线

```mermaid
xychart-beta
    title "wednesday-solutions/alfred 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-28", "2026-12-31"]
    y-axis "stars" 188 --> 193
    line [189, 191, 192, 191, 190, 191, 192, 191, 192, 192]
```

2026-12-03 189 → 2026-12-31 192（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `bb4f0f5e9a4d` · [字段定义](../../DATASET.md)*
