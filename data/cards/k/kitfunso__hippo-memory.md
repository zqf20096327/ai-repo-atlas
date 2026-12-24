# kitfunso/hippo-memory

⭐ 809 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/kitfunso/hippo-memory) · [官网](https://hippo-memory.com) · 个人维护

**给编码 agent 的共享记忆库：一处存储，所有 agent 读取**

Hippo 把你在某个编码 agent 里纠正过的规则与错误教训写入项目内 .hippo/ 存储（SQLite 加可提交的 markdown 镜像），其他 agent 会话启动时读取同一存储，避免切换 agent 重新教一遍。捕获靠会话结束 hook 与词形模式，默认零模型调用；可选安装本地 Transformers.js 嵌入器按语义检索，hippo sleep 等两个命令在配置 ANTHROPIC_API_KEY 时调用模型。MIT 许可，需 Node.js 22.16+，无其他运行时依赖。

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

- 单一存储供多个编码 agent 共读，支持 CLAUDE.md/.cursorrules/Slack 导入
- 默认路径零模型调用存储记忆，嵌入器本地运行（约 480 MB，可跳过）
- 支持 Claude Code/Codex/Cursor/Gemini CLI 等十余种 agent 接入及任意 MCP 客户端
- hippo dashboard 本地页面查看记忆健康与审核队列，支持 Tailscale 手机访问

## 适用场景

- 在 Claude Code 里纠正过的错误，切换到 Cursor 或 Codex 后不再重犯
- 团队把 markdown 记忆副本提交进仓库，在 pull request 中评审规则
- 从 git 提交历史批量学习最近 30 天的经验教训

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Inspired by the human hippocampus, hippo saves what you teach one coding agent in your repo, and your other agents r
> L25: Works with:    Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI, Pi, OpenClaw, OpenCode,
> L28: Storage:       SQLite with markdown mirrors you can read and commit

## 星数曲线

```mermaid
xychart-beta
    title "kitfunso/hippo-memory 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-24"]
    y-axis "stars" 792 --> 810
    line [793, 795, 796, 799, 801, 802, 803, 805, 807, 808, 809, 809]
```

2026-11-25 793 → 2026-12-24 809（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f0dbd805deb8` · [字段定义](../../DATASET.md)*
