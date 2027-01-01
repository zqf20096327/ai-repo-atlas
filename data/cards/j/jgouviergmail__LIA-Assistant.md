# jgouviergmail/LIA-Assistant

⭐ 93 · Python · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/jgouviergmail/LIA-Assistant) · [官网](https://lia.jeyswork.com) · 个人维护

**自托管、注重隐私的个人 AI 助手平台，带情感记忆与主动例程**

定位为个人/家庭自托管 AI 助手平台：把邮件、会议笔记、待办承诺聚合到一个界面，提供聊天、语音、关系复盘、主动例程、工具手动操作与按需 AI 辅助等功能，宣称含 60+ 模块。通过仓库根目录的引导式 install.sh 安装，要求 Linux 主机、Git、Python 与 Docker Compose，首次安装需 Anthropic 与 DeepSeek 的 API key，Gemini key 可选（用于记忆回溯与文档搜索）。支持多架构 Docker 镜像，可部署到 Raspberry Pi ARM64。许可为 AGPL v3，软件免费但托管与连接服务可能产生费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自托管、端到端的个人 AI 平台，60+ 构建模块，AGPL v3 许可
- 引导式安装器：生成 .env 与 Compose overlay、创建管理员账号、引导配置 provider key
- 手动工具界面无模型调用，AI 辅助按需触发（黄星标记）
- 支持 linux/amd64 与 linux/arm64 多架构镜像，可跑 Raspberry Pi

## 适用场景

- 在自己服务器上部署不依赖订阅服务的个人 AI 助手
- 用邮件、笔记与承诺记录准备一场对话或跟进
- 家庭场景下多人共用的自托管助手实例

## 场景标签

`AI 助手` `语音 Agent` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L13: This free, open-source, self-hosted AI assistant brings your emails, meeting notes and open commitments into view, 
> L19: LIA brings these two worlds together and creates its own category: a personal, family and sovereign AI platform fro
> L90: **Have these ready:** a supported Linux host, Git, Python and Docker Compose; see the installer prerequisites for v

## 星数曲线

```mermaid
xychart-beta
    title "jgouviergmail/LIA-Assistant 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 79 --> 94
    line [80, 83, 82, 83, 84, 85, 87, 88, 90, 91, 92, 93, 93]
```

2026-12-02 80 → 2027-01-01 93（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e241a3550051` · [字段定义](../../DATASET.md)*
