# Hello-CTF/NexTerm

⭐ 67 · Go · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Hello-CTF/NexTerm) · [官网](https://nexterm.work) · 组织维护 · 中文 README

**面向服务器运维者的自托管一体化终端工作台**

一个可自托管的终端工作台，覆盖 SSH、WinRM、Telnet、SFTP、Docker、MySQL/PostgreSQL/Redis 管理与端口转发、主机监控等运维功能。AI 部分：助手可读取终端、文件和容器排查问题，写操作需用户确认；模型可在设置中接入任意 OpenAI 兼容接口或 Anthropic Messages API 的 Claude。支持多用户、双因素认证、审计日志与加密同步。桌面端提供 Windows/macOS/Linux/Android/iOS 安装包，服务端通过脚本部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 助手读取终端、文件和容器排查问题，写操作需确认
- 持久终端：断网或关闭后回来接管并补回输出
- 支持 OpenSSH、Termius、PuTTY 等多种来源导入主机
- 多平台安装包与服务端自托管（多用户、2FA、审计日志）

## 适用场景

- 集中管理多台服务器的 SSH/WinRM 终端会话
- 让 AI 助手帮忙排查服务器与容器问题
- 用服务端在多设备间同步主机配置与凭据

## 场景标签

 · 领域:开发运维/终端工具

## 证据(README 行号)

> L19: - **AI 助手**：读取终端、文件和容器排查问题，写操作经你确认
> L54: 3. （可选）在「设置 → 模型」接入任意 OpenAI 兼容模型，或通过 Anthropic Messages API 接入 Claude 模型。

## 星数曲线

```mermaid
xychart-beta
    title "Hello-CTF/NexTerm 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-15", "2026-11-18", "2026-11-26", "2026-12-06"]
    y-axis "stars" 62 --> 68
    line [63, 66, 65, 66, 67, 67]
```

2026-11-06 63 → 2026-12-06 67（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `746c5c68d524` · [字段定义](../../DATASET.md)*
