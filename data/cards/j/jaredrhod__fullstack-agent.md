# jaredrhod/fullstack-agent

⭐ 1,321 · Batchfile · AGPL-3.0 · 推送 2026-08-30 · [GitHub](https://github.com/jaredrhod/fullstack-agent) · [官网](https://jaredrhod.com) · 个人维护

**给个人用户一键组装带记忆/语音/形象/手势的本地 AI agent**

面向想拥有个人 AI 助手的终端用户：一个安装向导（本身是 Claude Code 会话），把作者维护的四个开源仓库组装到用户机器上——ai-memory-vault 提供基于纯文本文件的持久记忆，backtalk 提供按住按键说话、扬声器播放回答的语音交互，ai-visualizer 提供与对话状态同步的全屏形象界面，barehands 提供摄像头手势操作屏幕内容（可选）。每件组件可单独选用；向导会保留用户已有的配置，不删除不迁移。更新通过 git pull 或 update.sh。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个组件各为独立开源仓库，安装时可任选组合
- 持久记忆构建于纯文本文件，跨会话保留且无大小上限
- 按键说话的语音交互，约一秒后扬声器给出带工具调用的回答
- 摄像头手势操作（barehands），无需头显或手柄

## 适用场景

- 在家搭一个能记住我工作上下文的个人语音助手
- 用摄像头手势在屏幕上移动笔记和图片
- 已有手搭的记忆/语音/形象组件，想交给向导统一接管并持续更新

## 场景标签

`Agent 记忆` `AI 助手` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Runs on:** Claude Code only; the installer itself is a Claude Code wizard. The $20 Pro plan is enough.
> L7: Not an agent that writes full-stack code. **An agent that HAS a full stack: memory, voice, and face, plus an optiona
> L21: - **The mind: ai-memory-vault.** A real, persistent memory built on plain text files your AI reads and writes. It r


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4145871b92c1` · [字段定义](../../DATASET.md)*
