# tiagovilasboas/openbot

⭐ 5 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/tiagovilasboas/openbot) · 个人维护

**自托管的九个 AI 机器人团队应用：主任机器人分派任务**

自托管的 Next.js Web 应用（PWA），在浏览器/手机上运行九个 AI 机器人，由一个主任机器人规划并将任务以 `@delegate` 逐个交给专家机器人（每轮最多三次、单跳无循环），也支持群聊与 Bot 间互发消息。服务器持有 API key 并调用模型与 GitHub，浏览器只与自己的服务器通信；每条外部操作请求用户批准。部署需 Node.js 24，机器人、技能、目标与例程均可编辑，密钥通过 `.env.local` 或 Connections 配置。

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

- 主任机器人 @delegate 分派给专家机器人并汇总一次回复
- 支持 MCP 工具、自定义技能（SKILL.md `/` 命令）与例程、唤醒调度
- 密钥保存在自托管服务器，支持本地 Ollama 兼容端点与 OpenRouter 免费模型
- Web Push 通知、语音输入输出、多语言（葡/英/西）

## 适用场景

- 在手机上以 PWA 形式运行自己的多机器人助手团队
- 让主任机器人把工程、安全、写作类任务分派给不同专家机器人
- 连接自己的 OpenAI 兼容端点或本地模型服务使用

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5: > A crew of AI bots that lives on your phone. A Chief of Staff leads and delegates, you pick the model, and your API
> L9:  Architecture: the app talks only to your server, which holds the keys and calls the model and GitHub
> L92: |Delegation|The main bot hands work to your other bots and brings back one summary. See How delegation works.|

## 星数曲线

```mermaid
xychart-beta
    title "tiagovilasboas/openbot 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-11"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-05 5 → 2026-12-11 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7f742af64429` · [字段定义](../../DATASET.md)*
