# Agentic-System-Lab/harness-relay

⭐ 77 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Agentic-System-Lab/harness-relay) · [官网](https://harnessrelay.app/) · 组织维护 · 中文 README

**本地工作区：编排多个编码 agent CLI 组队协作**

面向 AI-native 用户的本地桌面应用，将 Claude Code、Codex、Grok、Antigravity、Copilot、Muse Code 等六个官方 CLI 与 OpenCode、Goose、Cline、OpenHands、Pi 五个开源编码 agent 汇集在同一工作区。lead agent 按问题从模板挑选或设计团队（角色、模型、回合顺序），各 agent 以 roundtable/parallel/relay 方式对话并支持 @mention；提供 git worktree 并行编辑、每聊天权限审批、长期记忆、自动化与团队检查（如 npm test、提交格式）。支持 macOS/Windows/Linux 桌面端并可手机打开，也可在 GitHub Codespaces 免安装试用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在统一界面运行 11 个编码 agent CLI 与自定义 ACP harness，使用用户自己的登录与 API 密钥
- lead agent 自动选派/设计团队并做 lead review，回复失败时自动换模型或账号重试
- git worktree 并行编辑与 diff 审查，每个聊天可绑定至多 8 个工作目录
- 支持自有 OpenAI 兼容服务器（如 vLLM）作为模型后端

## 适用场景

- 把发布拆成多子任务项目并让多个 agent 并行推进
- 对财报、合同、银行流水等文档做多 agent 阅读与交叉审查
- 在自有 vLLM 服务器上运行多个 agent 完成合同 redline 等私密工作
- 多个编码 agent 在并行 worktree 中给出不同修复方案后择优应用

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: **Built for AI-native users.** A local workspace where the real **Claude Code, Codex, Grok, Antigravity, Copilot an
> L38: - **Eleven coding agents plus your own ACP harnesses, one local workspace**: the CLIs you already have, with their 
> L34: - **Redline a contract, on your own model server**: point Claude Code, Codex, Grok and the lead member at Qwen4 35B

## 星数曲线

```mermaid
xychart-beta
    title "Agentic-System-Lab/harness-relay 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 39 --> 80
    line [42, 43, 47, 48, 52, 53, 56, 57, 58, 63, 65, 66, 69, 70, 73, 74, 75, 76, 77]
```

2026-11-27 42 → 2026-12-26 77（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 low · 依据 README sha `99f96d9cec4b` · [字段定义](../../DATASET.md)*
