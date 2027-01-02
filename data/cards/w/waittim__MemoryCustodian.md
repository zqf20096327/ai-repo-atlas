# waittim/MemoryCustodian

⭐ 27 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/waittim/MemoryCustodian) · [官网](https://www.zekun.blog/2026/07/01/memory-custodian/) · 个人维护

**为编码 agent 提供仓库内持久化项目记忆的 CLI 与技能**

以纯 Markdown 形式将项目决策、约束、否决方案存入仓库 docs/memory/ 目录，通过 manifest 规则按任务类别与显式 scope 路由生成有界上下文包，供 Codex、Claude Code、Gemini 等编码 agent 跨会话读取。CLI 仅用 Python 标准库实现，离线运行，不依赖 RAG 或向量数据库；写入采用外部锁与事务日志，遗忘操作先预览、限定显式范围，并声明不重写 Git 历史或不保证完全擦除。提供 skill/plugin 安装脚本与 pip 可编辑安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 纯 Markdown 存储于仓库，可像代码一样评审、diff、回滚
- manifest 确定性路由有界上下文包，无 LLM 排序、无 RAG/向量库
- 仅 Python 标准库实现，零第三方运行时依赖，完全离线
- 外部锁与事务日志支持并发写入恢复与中断检测

## 适用场景

- 让编码 agent 在新会话中恢复已有的架构决策与约束
- 团队共享可评审的项目记忆文件并纳入版本控制
- 在 CI 或任意 shell 中用 CLI 检查记忆文件预算与冲突

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: It stores memory as plain Markdown in your repo and routes a bounded context pack using manifest rules, the supplied
> L109: 1. **Bootstrap stays thin.** `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` tell the agent where project memory lives.
> L214: - **Python stdlib only:** Zero third-party runtime dependencies; fully offline and lightweight.

## 星数曲线

```mermaid
xychart-beta
    title "waittim/MemoryCustodian 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-15", "2027-01-02"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-12-04 26 → 2027-01-02 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `58a7631600a0` · [字段定义](../../DATASET.md)*
