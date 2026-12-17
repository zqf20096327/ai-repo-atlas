# zero-yj-plus/antigravity-plugin-context-guard

⭐ 7 · JavaScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/zero-yj-plus/antigravity-plugin-context-guard) · 个人维护 · 中文 README

**为 Google Antigravity 用户提供 60s SSE 重试死循环与上下文膨胀的防护插件**

面向 Google Antigravity 编码代理用户的零依赖原生插件。包含运行时生命周期钩子（读取 transcript 尾部 64 KB 检测 EOF 错误并注入分块写入指令）、常驻规则（限制单次 write_file/edit_file 行数、将大文档读取派发给原生 invoke_subagent）、以及 /checkpoint-handoff 断点接力技能。通过 hooks.json + AGENTS.md + SKILL.md 三类文件实现，需 Node >= 18，安装后下一轮对话热生效。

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

- 运行时钩子检测 unexpected EOF 后自动注入 <=100 行分块写入指令
- Token 水位监控：85k 预警、140k 提示 /compact 或新会话
- write_file/edit_file 限 220 行，>40 KB 读取派发给原生子智能体
- .agent-progress.md 进度锚点支持新会话续接

## 适用场景

- Antigravity 中写大文件（长 schema/SQL 迁移）时反复报 unexpected EOF
- 长会话上下文逼近窗口上限需要预警与落盘交接
- 多阶段工程项目需要跨会话维护进度锚点

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A zero-dependency native plugin for **Google Antigravity** that eliminates **60-second SSE `unexpected EOF` retry de
> L31: 1. **Runtime Lifecycle Hooks (`hooks.json` + `scripts/guard-hook.mjs`)**

## 星数曲线

```mermaid
xychart-beta
    title "zero-yj-plus/antigravity-plugin-context-guard 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-17"]
    y-axis "stars" 5 --> 8
    line [6, 7, 7]
```

2026-12-10 6 → 2026-12-17 7（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `44a147e779cb` · [字段定义](../../DATASET.md)*
