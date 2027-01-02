# duozokker/hermes-agent-blood

⭐ 62 · HTML · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/duozokker/hermes-agent-blood) · 个人维护

**Nous Research Hermes Agent 的 Blood 语言社区重写版，单二进制**

由社区维护的非官方移植：用 Blood 语言重写 Hermes Agent，产出一个原生二进制，替代原版的 Python + Node.js 安装。移植以逐条行为对照方式进行，README 列明 7,242/7,875 项上游行为已被测试或录制运行证实，未移植项标注 not ported yet。功能覆盖流式对话与工具审批、多种模型格式接入、IRC/Telegram/Slack 等 10 个渠道的端到端网关、MCP 工具、仪表盘与桌面窗口。与原版共用 ~/.hermes 配置目录，但会话数据库文件格式不同，需通过 export/import 迁移。状态为进行中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件原生二进制（64.6 MB），替代 Python 与 Node.js 安装链
- 按上游行为逐项对照移植，7,242 项由测试或录制运行证实
- 支持 IRC/Telegram/Slack/Discord/Matrix/WhatsApp 等 10 个渠道端到端
- 工具密钥在进入模型、日志或数据库前被遮蔽的安全机制

## 适用场景

- 在无 Python/Node.js 环境的机器上以单二进制运行 Hermes Agent 风格的 CLI 助手
- 通过 Telegram、Slack 等聊天渠道接入对话代理
- 复用原有 ~/.hermes 的配置、技能与人设文件

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L24: |**Chat**|Streaming answers, tools with approval, resume, `/rollback`, `/pause`, `/personality`, skills and plugin 
> L3: A rewrite of Hermes Agent in
> L10: **Status: work in progress.** 7,242 of 7,875 upstream behaviours are proven by a test or a recorded run

## 星数曲线

```mermaid
xychart-beta
    title "duozokker/hermes-agent-blood 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2027-01-01 20 → 2027-01-02 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e90711ed7668` · [字段定义](../../DATASET.md)*
