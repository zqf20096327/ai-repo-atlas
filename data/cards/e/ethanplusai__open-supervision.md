# ethanplusai/open-supervision

⭐ 4 · Swift · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ethanplusai/open-supervision) · 个人维护

**macOS 上的编码 agent 活动审查工具，按严重度查看 Claude Code/Codex 记录**

读取本机 Claude Code、Codex、Grok Build 的会话日志，将记录的动作、请求摘录与工具结果并排展示，并按潜在影响分级（high/medium/routine）标记待审查项。菜单栏监控每约 30 秒采样最近日志，历史扫描可翻读更早的受支持日志与压缩归档。规则在本地 monitor.py 中运行且可检视；可选通过本机 Ollama 在本地对标记项提问。只读设计，不调用 agent、不安装钩子、无遥测，无需账户与模型即可工作。需自行从源码构建，无预编译安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按严重度分级标记 agent 动作（SQL 写入、部署、强推、递归删除等）
- 读取 Claude Code/Codex/Grok Build 的会话日志与压缩归档
- 可选接入本机 Ollama 做本地问答与标记解释，无远程回退
- 只读设计：不修改项目、不执行日志中的指令、无分析遥测

## 适用场景

- 审查编码 agent 是否做了超出请求范围的改动（如多余迁移）
- 按严重度优先检查高风险动作并标记已审项
- 无网络/无模型环境下仅用规则做本地 agent 活动监控

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L17: **Open Supervision** puts the recorded action, the available request excerpt and the tool result side by side. Star
> L50: 4. **Ask locally** for a second look. Keep **Automatic**, pick a local Ollama model or use **Rules only**. Selectin
> L97: Open **Agents → Local model** (⌘,) or use the menu at the top of **Ask locally**. Your choice is saved on this Mac 

## 星数曲线

```mermaid
xychart-beta
    title "ethanplusai/open-supervision 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-31 4 → 2027-01-01 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e507e58074a9` · [字段定义](../../DATASET.md)*
