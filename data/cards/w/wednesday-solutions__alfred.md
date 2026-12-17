# wednesday-solutions/alfred

⭐ 190 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/wednesday-solutions/alfred) · [官网](https://www.wednesday.is/mcp/?utm_source=github&utm_medium=alfred-repo) · 组织维护

**为 Claude Code 等 AI 编码代理提供技能手册的开源集合**

Wednesday Solutions 发布的开放核心（open core）项目：仓库内含 15 个 MIT 许可的 playbook/skill 文件（SKILL.md 格式），供 Claude Code、Codex、Cursor 及其他兼容 MCP/插件机制的编码代理读取后执行——覆盖代码评审、用户路径测试、变更影响分析、旧代码补测试等场景。连接版通过 MCP 端点接入，Pro 版按订阅提供私有 submodule 中的更多 playbook。安装途径包括 npx skills add、Claude Code/Codex 插件市场与 shell 安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个 MIT 许可的 SKILL.md 技能文件，代理按请求匹配读取
- 通过 MCP 端点或插件市场接入 Claude Code/Codex/Cursor
- 提供 npx skills add、插件市场与无 Node 的 shell 脚本安装
- 开放核心模式：仓库免费，Pro playbook 在私有 submodule 中

## 适用场景

- 让 AI 编码代理在改代码前先评估影响范围并等待确认
- 用真实界面点击的方式对 web 应用做端到端测试
- 对遗留代码库做模块审计并补齐测试

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: Each playbook is a short file your agent reads before it starts, so it tests every change in your real app and chec
> L216: - Each skill is a folder with a `SKILL.md`, plain Markdown your agent reads when your request matches it. Nothing 
> L21: Alfred is open core. The 15 playbooks in this repo are free forever and yours to keep. Alfred Pro gets you every pa

## 星数曲线

```mermaid
xychart-beta
    title "wednesday-solutions/alfred 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 188 --> 193
    line [189, 191, 192, 191, 190]
```

2026-12-03 189 → 2026-12-17 190（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `58e7b13b63d4` · [字段定义](../../DATASET.md)*
