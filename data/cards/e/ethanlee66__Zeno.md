# ethanlee66/Zeno

⭐ 13 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/ethanlee66/Zeno) · [官网](https://ethanlee66.github.io/Zeno/) · 个人维护 · 中文 README

**本地优先的个人 AI 待办工作台：在待办内完成工作**

Zeno 是本地优先的个人 agent 应用：把聊天、邮件、Git 等信号拉到本地，用本地规则蒸馏为待办；每个待办是可执行的工作台，可读仓库、按需检出隔离 Git worktree 改代码、跑测试、按本人语气起草回复。外发动作需显式批准，git push 默认锁定。桌面端覆盖 macOS/Windows/Linux，另提供 Android 伴侣应用经私有网络配对访问，无云账户。安装提供预构建包（需处理 ad-hoc 签名隔离）与源码构建（Rust ≥1.89、Node.js ≥22.19、pnpm）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个待办即 agent 工作台：按需检出隔离 Git worktree 编辑代码并运行测试
- 接入 Claude Code、Codex CLI、Antigravity、OpenCode 等多种 runner，带统一模型选择器
- 本地优先：数据为本地 Markdown 文件，凭据存系统钥匙串，沙箱运行与外发审批
- Android 伴侣应用经私有网络配对，支持远程审批与语音听写

## 适用场景

- 把聊天/邮件里的消息蒸馏成待办并在待办内完成代码修改与测试
- 需要所有外发消息和 git push 都经人工批准的 agent 使用方式
- 在私有网络内从 Android 手机远程审批和操控桌面端 agent 任务

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **A local-first personal agent — don't just track todos, get the work done right inside them.**
> L30: In most todo apps, capturing a task is where the tool stops — you still jump back into chat threads for context, sw

## 星数曲线

```mermaid
xychart-beta
    title "ethanlee66/Zeno 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-31 11 → 2027-01-02 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `b81e0cb675bf` · [字段定义](../../DATASET.md)*
