# 0xTaoZ/onebrain-rooms

⭐ 63 · Rust · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/0xTaoZ/onebrain-rooms) · [官网](https://tzheng.dev/projects/onebrain/) · 个人维护 · 中文 README

**把 Claude Code/Codex/Gemini 放进一个群聊并共享 git 记忆的 Mac 桌面应用**

macOS（Apple Silicon）桌面应用，将本机已装的编码 CLI（Claude Code、Codex、Gemini CLI）汇入同一个群聊，用 @ 提及路由到单个或全部 agent。核心机制是每个 agent 会话维护读取游标，增量提示只注入未见过的消息；另在 ~/OneBrain/brain 维护遵循 AGENTS.md 约定的 git 版本化 Markdown 团队记忆，每次运行以 agent 为作者提交。运行走用户已有订阅，不需要 API key，agent 运行可撤销，越界写入命令需逐次审批。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每 agent 读取游标的增量提示，100 轮对话输入 token 从 649k 降至 124k（自测基准）
- git 跟踪的共享团队记忆（~/OneBrain/brain），每次变更以 agent 为作者提交并可一键回滚
- 检测本机已有编码 CLI，使用用户自身订阅，无需 API key
- agent 运行可撤销，超出项目的写入命令只能逐次批准、不可永久放行

## 适用场景

- 让 Claude、Codex、Gemini 在同一任务上分工协作（规划/实现/评审）
- 多个编码 agent 间交接工作而无需重复粘贴上下文
- 长线程多 agent 会话中降低重复读取历史的 token 开销

## 场景标签

`Agent 记忆` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L39:  It finds the coding CLIs you already use. No API keys, your own subscriptions.
> L49: |**Needs**|A Mac with Apple Silicon (M1 or later) and at least one coding CLI you are signed in to: Claude Code, Co
> L123: |Incremental prompts|The runner records a read cursor for each agent session. It checks the stable prefix and find

## 星数曲线

```mermaid
xychart-beta
    title "0xTaoZ/onebrain-rooms 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 36 --> 65
    line [38, 40, 41, 49, 52, 63]
```

2026-11-30 38 → 2026-12-06 63（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `06459b02ca23` · [字段定义](../../DATASET.md)*
