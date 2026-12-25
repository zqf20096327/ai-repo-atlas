# PlutoKeating/dsh-lark-bot

⭐ 46 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/PlutoKeating/dsh-lark-bot) · [官网](https://dsh-lark-bot.plutokeating.beer) · 个人维护 · 中文 README

**把 DeepSeek Harness coding agent 接入飞书的桥接机器人**

以 dsh 插件形式运行的飞书/Lark 桥接机器人：通过 WebSocket 长连接绑定飞书应用，无需公网 IP 与服务器。支持流式过程卡片、会话隔离的 git worktree 工作区、同群并行任务、/role 多角色切换、跨会话通知，以及 /config 卡片内切换供应商与热更新密钥；dsh 崩溃后安全网守护仍可回复并进入 safemode 自愈。前置要求本机已装 dsh 并配置 DEEPSEEK_API_KEY，Node.js ^24.22.3 或 >=26.13.1，Linux/macOS/Windows 通用。AGPL-3.0，商用需另行授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫码绑定飞书，WebSocket 出站长连接免公网服务器
- dsh 崩溃后安全网守护仍可回复，/safemode 自愈并恢复排队任务
- 每会话自动创建隔离 git worktree，支持并行多任务与多角色 Agent
- /config 卡片对话内切换供应商、模型与密钥热更新

## 适用场景

- 在手机飞书里远程指挥本机 coding agent
- 群聊中并行运行多个开发任务并跨会话接收完成通知
- 为团队配置 PM/开发/文档等角色的 agent 协作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: 让 DeepSeek Harness 成为你飞书里的一员，在手机、群聊、话题里直接指挥本机 coding agent。
> L118: - **DeepSeek Harness（`dsh`）**：已验证 **0.3.0-rc.4**（2026-12-22），经官方 `@deepseek-ai/dsh-sdk-client` 接入；锁定版本与升级政策见 `docs

## 星数曲线

```mermaid
xychart-beta
    title "PlutoKeating/dsh-lark-bot 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-24", "2026-12-25"]
    y-axis "stars" 44 --> 47
    line [45, 46, 46]
```

2026-11-26 45 → 2026-12-25 46（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1e1ddd6f8bfb` · [字段定义](../../DATASET.md)*
