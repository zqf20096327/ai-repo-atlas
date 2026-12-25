# gchatrian/olaf

⭐ 3 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/gchatrian/olaf) · 个人维护

**把 Claude Code 变成常驻电脑、经 Telegram 指挥的私人助理与系统管理员**

以用户级服务运行的封装层：在 Linux（含树莓派）、macOS、Windows 上常驻 Claude Code，通过 Telegram 机器人接收文本指令并回执结果。机制上提供安装器、Telegram 插件配置、配对与白名单访问控制、定时任务（journal 与 schedule 文件）、网页仪表盘，以及关键操作前经 Telegram 确认的安全策略。附带 Gairdener 浇水与 AI 视频监控两个示例服务。默认配置下执行真实主机命令且不必逐次确认，README 提示需阅读安全文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Telegram 远程下发任务，关键操作先确认再执行
- 定时任务与日志 journal 支持周期性报告与提醒
- 通过 Chrome 登录态代读网页、起草邮件与社媒内容
- 多台 Olaf 经同一 Claude 账户互发消息协作

## 适用场景

- 出门在外用手机管理家里常开电脑的系统维护
- 每天早晨自动收到磁盘与系统更新报告
- 让助手代看网站统计并草拟社媒回复待确认
- 树莓派上接传感器与摄像头做浇水和看家提醒

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: Olaf turns Claude Code into an always-on **butler** for your home: a personal assistant, a system administrator and 
> L11: It runs as a user-level service on Linux, macOS or Windows. You send it tasks in a Telegram chat, by text or from y
> L87: **System administrator.** It looks after the computer it runs on: "how much disk space is left?", "install this pac

## 星数曲线

```mermaid
xychart-beta
    title "gchatrian/olaf 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `33aa21d2fbc0` · [字段定义](../../DATASET.md)*
