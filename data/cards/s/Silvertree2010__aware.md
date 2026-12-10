# Silvertree2010/aware

⭐ 3 · Shell · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/Silvertree2010/aware) · 个人维护

**让任意 LLM agent 感知时间、机器、并发会话与用量预算**

aware 由五个小模块组成，通过三种形式交付：可粘贴的 AWARE.md 会话协议、标准 Agent Skills 目录、以及带 hooks 的 Claude Code 插件。CLI 是单个 POSIX shell 脚本，无 jq/Python/Node 依赖，提供时间、机器环境、同机其他 agent 会话、token 用量窗口与用户专业水平五类上下文；会话间可通过 RAM 声明与消息文件协作，状态存于 ~/.aware，数据不出本机。支持 macOS/Linux，Windows 需 WSL 或 Git Bash；多会话感知在隔离容器内无效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个模块：time/environment/multi/token/user-aware
- 零安装方式：粘贴 AWARE.md 链接即可用于任意 LLM 会话
- 单文件 POSIX sh CLI，无外部依赖
- 会话间通过 PID 识别、RAM 声明与 inbox 消息协调

## 适用场景

- 多个 agent 会话同机工作前互相确认内存占用
- 让 agent 根据用量窗口剩余预算调整行为
- 让 agent 根据用户在特定主题的水平调整术语与深度

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L19: `aware` is a set of five small modules that fix this. They come in three forms: a prompt you paste, a set of skills
> L116: `bin/aware` is one POSIX shell script for macOS and Linux. It has no dependencies: no `jq`, no Python, no Node.

## 星数曲线

```mermaid
xychart-beta
    title "Silvertree2010/aware 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `4ad5c2f32b9e` · [字段定义](../../DATASET.md)*
