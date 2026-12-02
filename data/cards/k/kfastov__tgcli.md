# kfastov/tgcli

⭐ 46 · JavaScript · MIT · 推送 2026-11-12 · [GitHub](https://github.com/kfastov/tgcli) · 个人维护

**个人 Telegram 账号的 CLI 客户端与消息归档工具，可选 MCP 服务**

基于 MTProto（非 bot API）的 Telegram 命令行客户端：提供登录认证、消息归档回填与实时同步、按会话列出/搜索/发送消息等命令，数据存于本地 messages.db，命令经后台常驻的 tgcli server 执行，支持 --json 机器可读输出与每日一次的版本更新检查。可选启用 MCP 服务器（默认绑定 127.0.0.1:8080），供 MCP 客户端接入访问个人账号数据。通过 npm 或 Homebrew 安装，开发运行需 Node 22。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MTProto 协议访问个人账号，归档回填与实时同步
- 消息列表、搜索（含 archive 来源）、发送等 CLI 命令，支持 --json 输出
- 可选 MCP 服务器，可配置 host/port，供 MCP 客户端接入
- npm 与 Homebrew（自建 tap）两种安装途径

## 适用场景

- 在终端里读取、搜索和归档我的 Telegram 消息
- 把个人账号数据通过 MCP 暴露给本地 agent 客户端
- 在服务器上后台同步并备份聊天记录

## 场景标签

 · 领域:通信/即时消息工具

## 证据(README 行号)

> L3: Telegram CLI with background sync and an optional MCP server for your personal account (MTProto, not bot API).
> L55: ## MCP (optional)

## 星数曲线

```mermaid
xychart-beta
    title "kfastov/tgcli 星数(近 4 点)"
    x-axis ["2026-10-30", "2026-11-12", "2026-11-25", "2026-12-02"]
    y-axis "stars" 43 --> 47
    line [44, 45, 46, 46]
```

2026-10-30 44 → 2026-12-02 46（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `69481554fda0` · [字段定义](../../DATASET.md)*
