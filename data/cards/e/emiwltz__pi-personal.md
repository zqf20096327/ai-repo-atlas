# emiwltz/pi-personal

⭐ 3 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/emiwltz/pi-personal) · 个人维护

**常驻本机、经 Telegram 随时可达的个人 pi agent**

将 pi 编码 agent 与 Herdr Core 后台终端组合成可长期驻留的个人代理：消息经端口（普通文件文件夹）进出，Telegram 内置为通道，其他服务可用任意语言写小程序接入。提供 pp 命令查看状态、管理扩展与更新；崩溃或重启后自动恢复并接续中断的工作；模型、指令、许可名单可通过对话让 agent 自行修改。限制：无沙箱，agent 拥有用户账户的全部权限；版本 0.6 处于早期，长时连续运行等场景尚未验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一行脚本安装，向导五步完成模型接入与 Telegram 通道配置
- 后台常驻，崩溃或机器重启后自动恢复并接续中断工作
- pp/pp ext 菜单化管理状态、扩展、更新，复用 pi 扩展机制
- 消息经文件端口进出，不丢失、不重复处理，每条必有回复或错误

## 适用场景

- 在手机 Telegram 上随时指挥家里的 agent 干活并收发文件
- 树莓派等低功耗设备上长期运行个人代理
- 通过对话让 agent 自行改模型、改指令、管权限

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L12: Pi-Personal gives you an agent of your own: a pi session that lives on your machine, in Herdr Core, and answers whe
> L49:  Telegram, your terminal or a script write a message as a file into the port; your agent, pi in Herdr Core, takes o
> L53: - **pi** is the agent, with its tools, extensions, skills and MCP servers.

## 星数曲线

```mermaid
xychart-beta
    title "emiwltz/pi-personal 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `3a4cfb3a47c0` · [字段定义](../../DATASET.md)*
