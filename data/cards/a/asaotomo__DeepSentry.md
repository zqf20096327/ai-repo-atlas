# asaotomo/DeepSentry

⭐ 44 · Go · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/asaotomo/DeepSentry) · [官网](https://www.hx0.store/products/deepsentry) · 个人维护 · 中文 README

**运维与安全团队用自然语言指挥的终端 AI 巡检与应急 Agent**

以 Go 编写、运行在 Windows/macOS/Linux 终端的 AI 安全运维 Agent：用户用中文下达任务，Agent 调用 82 个内置工具完成系统巡检、SSH 登录日志审计、WebShell 排查、端口与数据库暴露面探测、多主机批量巡检，并生成 Markdown/Word 报告与 SHA256 证据链。支持本地、SSH/SFTP/Telnet/FTP/串口/Fleet/WebShell 多种目标，可经微信/QQ/飞书等聊天渠道下发任务与确认高危操作。敏感内容可在发往模型前用本地小模型+正则脱敏（默认关闭，README 声明不能保证覆盖所有敏感值）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 82 个内置工具、15 个协作角色，覆盖巡检/审计/暴露面探测/CTF 辅助
- 支持本地、SSH/SFTP/Telnet/FTP/Console 串口、Fleet 多主机与 WebShell 接入
- 微信/QQ/企业微信/飞书/钉钉聊天机器人下发任务与高危操作确认
- 本地脱敏后发模型，任务结果保存为 Markdown 与可校验证据档案

## 适用场景

- 日常服务器巡检与上线前交付验收
- 排查 SSH 爆破、异常登录和可疑 WebShell
- 从手机聊天软件远程指挥巡检并收取报告
- CTF/AWD 演练中做初筛与批量值守（授权环境）

## 场景标签

`聊天机器人` `网络安全` · 领域:对话与助手

## 证据(README 行号)

> L16: **DeepSentry 是运行在 Windows、macOS 和 Linux 上的 AI 安全运维助手。** 运维人员和安全团队可以在终端用中文下达任务。程序调用本机工具或连接已授权的远程设备，汇总检查结果，并保留可复核的执行记
> L41: 本版新增 **智能脱敏、Console 串口管理、连接热切换与自然语言设置**，继续保留多 Agent、远程巡检、聊天机器人、Office/PDF 文档与审计证据。当前共 **82 个内置工具、15 个协作角色**。随附 Hawk
> L76: 核心能力：中文全屏终端、本地 / SSH / SFTP / Telnet / FTP / Console / 多主机、82 个内置工具、临时网页/FTP 文件台、DeepSeek 联网搜索与三协议思考模式适配、会话恢复、定时任务、

## 星数曲线

```mermaid
xychart-beta
    title "asaotomo/DeepSentry 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-10", "2026-12-28", "2026-12-30"]
    y-axis "stars" 41 --> 45
    line [42, 43, 44, 44]
```

2026-12-01 42 → 2026-12-30 44（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `777023c00e7b` · [字段定义](../../DATASET.md)*
