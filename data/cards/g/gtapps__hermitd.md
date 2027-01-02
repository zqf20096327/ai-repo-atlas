# gtapps/hermitd

⭐ 94 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/gtapps/hermitd) · [官网](https://hermitd.dev) · 组织维护

**本地自托管的持久化 Claude Code 插件型 agent**

以 Claude Code 插件形式安装的持久化 agent：运行在自己的文件夹与 Git 仓库中，具备跨压缩与重启的会话连续性、外部 watchdog 会话恢复、心跳与定时例程（routines）、页面监视等主动工作机制。通过 hermitd-relay 连接 Discord、Telegram、iMessage 等 chat 平台，支持多用户角色与访问控制，可添加 skills、hooks、MCP servers 与 mods 进行定制。使用 Claude 订阅或 API key 计费，支持 Linux/macOS 及 Windows WSL2，可本机或 Docker 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久化状态与会话交接，watchdog 恢复失败会话
- 心跳、定时例程与监视，Monitor 与 prechecks 可不消耗模型 token
- 多用户聊天接入与分组权限控制（基于 Claude Code 原生 hooks/permissions）
- 支持 OpenClaw/Hermes 等其他 agent 的插件与配置导入

## 适用场景

- 团队共享一个常驻 agent 分派与跟进任务
- 在手机聊天中接管本机 agent 的浏览器操作
- 定时例程与页面变更监视的自动化

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: # Persistent Claude Code agent, local, fully customizable.
> L20: **It's Claude Code.** No new harness, no wrapper. Continue the same session in your terminal or the Claude app via 
> L109: - **Work through chat.** Assign work and receive results in your connected chat. Longer assignments get threaded p

## 星数曲线

```mermaid
xychart-beta
    title "gtapps/hermitd 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-21", "2026-12-22", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 87 --> 95
    line [88, 89, 91, 92, 93, 94, 94]
```

2026-12-04 88 → 2027-01-02 94（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `80c96753c32c` · [字段定义](../../DATASET.md)*
