# dotcomjack/grux

⭐ 34 · Swift · MIT · 推送 2026-12-06 · [GitHub](https://github.com/dotcomjack/grux) · [官网](https://gruxai.com) · 个人维护

**macOS 本地运行的 AI agent，带 shell 快照撤销与纯文本日志**

面向 macOS 用户的 AI agent：通过持久终端会话在项目中执行 shell 命令，命令前对项目做 shadow git 快照，破坏性命令可撤销；每条命令写入纯文本日志。模型接入方式三种：用户自有 API key、自行添加的 OpenAI 兼容端点、或经 Ollama 使用本地模型（含为其专门训练的 Grux Local，基于 Qwen 3.5 微调，按内存提供 2B/4B/9B）。无 Grux 账号与服务器；部分功能需 Anthropic key 或 Claude Code CLI。提供 Grux.dmg 与 brew cask 安装，需 Apple silicon 与 macOS 14+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- shell 命令前快照到 shadow git 仓库，支持 undo 恢复文件
- 每条命令写入纯文本日志；无 Grux 账号、服务器与订阅
- Grux Local 本地模型（Qwen 3.5 微调，Apache-2.0），按 Mac 内存提供 2B/4B/9B
- 并行 agent swarm、iOS 模拟器构建、屏幕操作、设备端说话人分离转写

## 适用场景

- 在 Mac 上用本地模型运行 AI agent 处理终端任务
- 开发中让 agent 执行 shell 命令并可通过 undo 回滚
- 不向模型服务商泄露本地聊天数据的离线使用场景
- 用 agent 管理邮件、日历、会议转写等 Mac 本地资料

## 场景标签

`多智能体` `编码 Agent` `AI 助手` `语音识别` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Grux is an open source AI agent for macOS that can run entirely on your Mac,** on
> L7: with its own key, or a local model through Ollama and no key at all.
> L111: Grux's own local model, for when you want chat on your Mac and no key at all. It is

## 星数曲线

```mermaid
xychart-beta
    title "dotcomjack/grux 星数(近 5 点)"
    x-axis ["2026-11-11", "2026-11-15", "2026-11-29", "2026-12-06", "2026-12-10"]
    y-axis "stars" 30 --> 35
    line [31, 32, 33, 34, 34]
```

2026-11-11 31 → 2026-12-10 34（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `85d3e907a0d9` · [字段定义](../../DATASET.md)*
