# flyingriverhorse/Koloni

⭐ 3 · Python · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/flyingriverhorse/Koloni) · [官网](https://koloni.skyulf.com) · 个人维护

**让多个 AI 编码 CLI 以团队协作的本地工作台**

KOLONİ 在本机将 Claude Code、Codex、GitHub Copilot CLI、agy 及本地 llama.cpp 服务器或任意 OpenAI 兼容 API 并排接入同一聊天，由 Orchestrator 将任务拆分给 31 个内置角色（Coder/Reviewer/Tester 等），每个子代理在项目独立副本中工作，改动以带 diff 和测试结果的卡片返回，由用户批准合入或丢弃。仅监听 127.0.0.1，不发送遥测；各 CLI 的代码仍发送至其自身服务。项目自称处于 alpha 阶段，需 Python 3.12–3.14、Node.js 24 与 Git，从源码安装运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 CLI/多后端并排接入：Claude Code、Codex、Copilot CLI、llama.cpp、OpenAI 兼容 API
- Orchestrator 拆分任务给 31 个内置角色，子代理在独立副本工作，改动以卡片返回待批准
- 自动运行用户测试命令并在回答下报告检查结果（Checked 区块）
- 令牌/额度按 provider 与模型统计，含月度预算与用量页面

## 适用场景

- 用一条消息把任务分派给多个编码代理团队协作完成
- 在合入前逐卡片审查代理的代码改动与测试结果
- 通过待办列表让代理在离开期间逐任务推进工作

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L18: KOLONİ runs Claude Code, Codex, GitHub Copilot CLI and agy, plus a local llama.cpp server or
> L19: any OpenAI-compatible API, side by side in one chat with a canvas. The Orchestrator hands parts of the job to

## 星数曲线

```mermaid
xychart-beta
    title "flyingriverhorse/Koloni 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `6b714474035a` · [字段定义](../../DATASET.md)*
