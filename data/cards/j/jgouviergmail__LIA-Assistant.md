# jgouviergmail/LIA-Assistant

⭐ 91 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/jgouviergmail/LIA-Assistant) · [官网](https://lia.jeyswork.com) · 个人维护

**自托管、注重隐私的个人 AI 助理平台（60+ 模块）**

面向个人与家庭的自托管 AI 助理平台，聚合邮件、会议纪要、待办承诺等个人资料，提供对话简报、邮件草稿审批、语音会话、例行任务与每日简报等功能，共 60+ 构建模块，支持六种语言界面。客户端覆盖浏览器、iOS/Android 及 ESP32-S3 徽章硬件；服务端以引导式安装脚本（install.sh）部署，生成 .env 与 Compose 配置，可运行于 LAN、自有反向代理或 Caddy 托管 HTTPS，并支持 Raspberry Pi（ARM64）多架构镜像。AGPL v3 许可，软件免费，托管与外部服务可能产生费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 引导式安装器生成 .env、Compose overlay 并验证安装 beyond /ready
- 邮件/日历/任务/文件等工具可手动操作，不调用模型；AI 调用按需点击触发
- 支持 Raspberry Pi ARM64 多架构 Docker 镜像
- 可选 Google Gemini key 用于记忆召回与语义文档检索

## 适用场景

- 在自家服务器上部署不依赖订阅的私人 AI 助理
- 对话前汇总项目简报、邮件与会议纪要并标记冲突
- 通过例行任务、提醒与每日简报管理日程
- 家庭多设备访问同一自托管助理实例

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L13: This free, open-source, self-hosted AI assistant brings your emails, meeting notes and open commitments into view, 
> L21: A complete environment of 60+ building blocks under the free AGPL license, combining an AI that can act for you, ev
> L88: **Have these ready:** a supported Linux host, Git, Python and Docker Compose; see the installer prerequisites for v

## 星数曲线

```mermaid
xychart-beta
    title "jgouviergmail/LIA-Assistant 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 79 --> 92
    line [80, 83, 82, 83, 84, 85, 87, 88, 90, 91, 91]
```

2026-11-27 80 → 2026-12-26 91（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `91dafc93dbaa` · [字段定义](../../DATASET.md)*
