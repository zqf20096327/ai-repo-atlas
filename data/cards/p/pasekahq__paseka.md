# pasekahq/paseka

⭐ 13 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/pasekahq/paseka) · 组织维护 · 中文 README

**自托管在私人服务器、经 Telegram 对话的个人 AI 助手**

运行在自己服务器上的个人 AI 助手，通过 Telegram 与用户对话，提供记忆档案、事实花园（含向量检索）、密钥保管（助手可使用但不读取）、任务 hive 与插件（饮食记录、财务、运动、Garmin）。Rust 编写，生成小型静态二进制，空闲时不唤醒守护进程。通过 bootstrap 脚本安装在 Ubuntu 24.04 主机上，配套 Ansible 加固 playbook、Web 仪表盘、每日备份与 systemd 单元；另支持由 AI agent 代为完成安装。当前为 alpha 状态，面向能按 runbook 操作的测试者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Telegram 机器人 + Web 仪表盘双入口，密钥可存取但不进入模型上下文
- 记忆档案与事实花园含向量检索与夜间整理任务
- bootstrap.sh 一键安装，含 Ansible 服务器加固 playbook 与 systemd 服务
- 支持 AI agent 通过 ssh 与设备码登录代为安装

## 适用场景

- 在自有服务器上运行一个记得自己生活上下文的私人助手
- 通过 Telegram 随时与助手交互并保存密码等秘密
- 用插件记录饮食热量、财务与运动数据

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: A personal AI assistant that runs on your own server and talks to you in Telegram. It remembers
> L87: agent loop, the Telegram channel, the owner inbox, the memory archive and the garden of facts

## 星数曲线

```mermaid
xychart-beta
    title "pasekahq/paseka 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-24", "2027-01-01"]
    y-axis "stars" 4 --> 14
    line [5, 6, 8, 11, 12, 13, 13]
```

2026-12-03 5 → 2027-01-01 13（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4b2e77996ee8` · [字段定义](../../DATASET.md)*
