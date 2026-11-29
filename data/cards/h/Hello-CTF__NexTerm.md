# Hello-CTF/NexTerm

⭐ 67 · Go · MIT · 推送 2026-11-27 · [GitHub](https://github.com/Hello-CTF/NexTerm) · [官网](https://nexterm.work) · 组织维护 · 中文 README

**可自托管的运维终端工作台，带 AI 助手排查问题**

面向服务器运维的一体化终端工作台：提供持久终端、命令块与历史回放、分屏与布局模板、SFTP 远程文件、Docker、MySQL/PostgreSQL/Redis 管理、端口转发、主机监控、RDP/VNC 连接，以及从 Termius/PuTTY 等迁移导入主机。AI 部分为可选功能：AI 助手读取终端、文件与容器内容辅助排查，写操作需用户确认；用户可自行接入任意 OpenAI 兼容模型或经 Anthropic Messages API 接入 Claude。桌面端提供多平台安装包，服务端可自托管并支持多用户、双因素认证与审计日志。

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

- AI 助手读取终端、文件和容器排查问题，写操作经用户确认
- 支持接入任意 OpenAI 兼容模型与 Anthropic Messages API
- 持久终端：断网或关闭 App 后继续运行并补回输出
- 从 OpenSSH 配置、Termius、PuTTY、MobaXterm、Xshell、SecureCRT 导入主机

## 适用场景

- 统一管理多台服务器的 SSH/WinRM 终端与凭据
- 用 AI 助手在终端里辅助定位容器或日志问题
- 自托管多用户环境，带双因素认证与审计日志
- 从 Termius/PuTTY 等工具迁移主机配置

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L19: - **AI 助手**：读取终端、文件和容器排查问题，写操作经你确认
> L54: 3. （可选）在「设置 → 模型」接入任意 OpenAI 兼容模型，或通过 Anthropic Messages API 接入 Claude 模型。

## 星数曲线

```mermaid
xychart-beta
    title "Hello-CTF/NexTerm 星数(近 10 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-18", "2026-11-26", "2026-11-29"]
    y-axis "stars" 61 --> 68
    line [62, 64, 66, 67, 63, 66, 65, 66, 67, 67]
```

2026-10-27 62 → 2026-11-29 67（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `2b8952a34691` · [字段定义](../../DATASET.md)*
