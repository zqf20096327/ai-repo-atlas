# voideditor/void

⭐ 28,680 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/voideditor/void) · [官网](https://voideditor.com) · 组织维护

**给开发者的编码 agent 聊天桌面应用，每会话独立 git worktree**

Electron 桌面应用：以侧栏管理项目与 git worktree，用户以 spec 逐项下达任务，agent 在各自 worktree 中读写文件、运行 shell 与后台任务、使用终端和浏览器面板、启动子 agent；文件改动与命令默认需先确认。会话通过 Vercel AI SDK 接入 models.dev 目录中的任意 provider，支持 API key、AWS/Google/Azure 云凭证及本地 Ollama、LM Studio、vLLM。worktree 由 copy-on-write 克隆生成，附带 node_modules 与缓存。需登录 Void 账户，内置遥测可关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个聊天 agent 在独立 git worktree 中工作，copy-on-write 克隆复用 node_modules 与缓存
- 经 Vercel AI SDK 接入 models.dev 目录内任意 provider，含本地 Ollama/LM Studio/vLLM 与 OpenAI 兼容 API
- agent 可读写文件、运行命令与后台任务、使用终端与浏览器面板、启动子 agent
- Apple silicon 上支持系统级本地语音听写，音频不上传

## 适用场景

- 用 spec 逐项驱动编码 agent 并行处理任务
- 在隔离 worktree 中审查 agent 的未提交改动
- 通过本地模型离线运行编码 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: A desktop app for chats with coding agents, each working in its own git worktree. Write what you want as a spec, an 
> L24: |`apps/desktop`|Electron app (React renderer): a sidebar of projects, each with a folder (a git repository) or none

## 星数曲线

```mermaid
xychart-beta
    title "voideditor/void 星数(近 7 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 28679 --> 28694
    line [28683, 28684, 28686, 28689, 28692, 28693, 28680]
```

2026-12-13 28,683 → 2026-12-20 28,680（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3df5a216a705` · [字段定义](../../DATASET.md)*
