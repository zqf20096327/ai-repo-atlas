# Nightbr/factorai

⭐ 37 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Nightbr/factorai) · [官网](https://factorai.build/) · 个人维护

**为 AI agent 会话设计的多会话桌面开发环境**

factorai 是一款开源桌面应用，将以会话（而非文件）为工作单元：在真实终端中运行多个 Claude Code 或 Codex CLI agent，用状态点与桌面通知标记工作/等待/停止，可在 Terminal 与 Chat 两种视图查看同一会话并排队消息；支持按 cron 调度的 routine 后台任务、跨全部转录的全文搜索、diff 与 commit 图审计面板。数据全部本地存储，无遥测、无账号；听写通过 Hugging Face 下载的模型在本地转写。macOS/Linux/Windows 提供安装包，状态为 alpha。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 agent 并行：每个会话是真实 claude/codex CLI，关闭窗口即终止全部 agent
- Terminal 与 Chat 双视图查看同一会话，可排队消息与语音听写
- routine：按 cron 保存的提示词，后台运行并补跑错过的任务
- 跨 ~/.claude 与 ~/.codex 全文搜索，无导入无复制

## 适用场景

- 同时监督多个编码 agent 并在它们等待决策时收到通知
- 给项目设置夜间分诊、每周依赖升级等定时后台任务
- 搜索和审计历史上所有 agent 会话的改动与提交

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Agentic Development Environment for the AI era
> L25: file.** You supervise, decide, review, and set the rules. Agents do the rest.
> L30: Each session is the real `claude` or `codex` CLI in a real terminal, and keeps

## 星数曲线

```mermaid
xychart-beta
    title "Nightbr/factorai 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-22", "2026-12-27", "2027-01-02"]
    y-axis "stars" 33 --> 38
    line [34, 35, 36, 37, 37]
```

2026-12-04 34 → 2027-01-02 37（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c5a37002f425` · [字段定义](../../DATASET.md)*
