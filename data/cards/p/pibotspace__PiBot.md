# pibotspace/PiBot

⭐ 1,011 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/pibotspace/PiBot) · [官网](https://pibot.space) · 组织维护 · 中文 README

**本地运行的 AI Bot 团队桌面应用，操作前请求批准**

基于 pi agent 内核的 Electron 桌面应用，用户创建带角色、模型、权限与记忆的 Bot，可单聊或群聊协作，在指定工作文件夹内规划、执行命令、编辑文件。每个工具调用经过统一策略引擎，命令在沙箱运行并记录审计日志，macOS 上可从自动检查点回滚。数据与密钥保存在本机，无遥测，支持手机端远程批准。安装方式为官网下载桌面安装包或从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Bot 团队协作：单聊/群聊 + 协调者规划与任务分派
- 沙箱执行 + 统一策略引擎 + 审计日志，macOS 支持检查点回滚
- Claude Code、Codex、Cursor、OpenCode、Antigravity 可作为 Bot 接入
- 本地模型经 Ollama，或接 OpenRouter 与自有 API key

## 适用场景

- 在本地电脑上让多个 AI Bot 协作完成开发/研究/写作任务
- 外出时通过手机批准 Bot 的风险操作并获取结果
- 以受控沙箱方式让 AI 操作浏览器与文件

## 场景标签

`多智能体` `浏览器自动化` `编码 Agent` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L6: agent kernel.
> L12: - **Bring your coding agents.** Claude Code, Codex, Cursor, OpenCode and Antigravity join as Bots
> L121: The agent kernel is pi, pinned as an npm dependency and


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `016ee3c5c9d1` · [字段定义](../../DATASET.md)*
