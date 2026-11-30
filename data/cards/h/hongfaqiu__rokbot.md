# hongfaqiu/rokbot

⭐ 195 · JavaScript · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/hongfaqiu/rokbot) · [官网](https://rokbot.cosfoc.com) · 个人维护 · 中文 README

**自托管私有 AI 助手 Host 与六端客户端：数据本地、模型自选**

以 Docker Compose 部署在自有服务器上的 AI 助手方案：Host 侧提供多端同步、模型路由（兼容 OpenAI Chat Completions/Responses 与 Anthropic Messages 协议，每路由最多 8 个备用模型）、用量报表、Bot 自管理与多 Bot 群聊；客户端覆盖网页、macOS、Windows、Linux、安卓与 iOS。包含云电脑（Linux 桌面容器，VNC 接管）、画布托管、语音与生图（接自配服务）。客户端不直接分发安装包，需自行打补丁构建；非商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 OpenAI 与 Anthropic 协议，6 个场景独立模型路由、每路最多 8 个备用
- 六端客户端连同一 Host，配对码接入、全端关闭遥测
- 内置 Linux 桌面容器云电脑，可 VNC 查看与接管，另支持本机命令执行
- rokbot 命令行一键部署、环境检查、更新回滚

## 适用场景

- 在自己服务器上搭建数据不出本地的私人 AI 助手
- 从 Grok Bot 迁移 Bot、记忆与技能到自托管环境
- 让 Bot 操作远程 Linux 容器或本机电脑执行任务
- 手机与电脑之间接力查看和续跑同一个 Bot 会话

## 场景标签

`AI 助手` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  部署在你自己服务器上的私有 AI 助手：数据留在本地，模型自己选，网页、桌面和手机随时接力。
> L33: - **模型自己选**：兼容 OpenAI Chat Completions、OpenAI Responses 和 Anthropic Messages，接哪家服务、用哪个模型由你决定。
> L46: - **六端覆盖**：网页、Mac、Windows、Linux（x64 / arm64）、安卓和 iOS 连同一台 Host，电脑上布置的任务可以在手机上接着看。

## 星数曲线

```mermaid
xychart-beta
    title "hongfaqiu/rokbot 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 57 --> 207
    line [69, 132, 195]
```

2026-11-28 69 → 2026-11-30 195（+126）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7e7b534a3dbd` · [字段定义](../../DATASET.md)*
