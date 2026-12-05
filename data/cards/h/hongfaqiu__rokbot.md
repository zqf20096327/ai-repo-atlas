# hongfaqiu/rokbot

⭐ 265 · JavaScript · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/hongfaqiu/rokbot) · [官网](https://rokbot.cosfoc.com) · 个人维护 · 中文 README

**自托管的私有 AI 助手：多端客户端自选模型部署**

以 Docker 部署在自己服务器上的 AI 助手方案：Host 与 Linux 执行桌面容器构成服务端，配套网页、macOS、Windows、Linux、安卓、iOS 六端客户端，用 6 位配对码接入。模型侧兼容 OpenAI Chat Completions/Responses 与 Anthropic Messages 协议，支持 6 个场景各配路由与最多 8 个备用模型。功能含输入建议、语音、生图、画布托管、用量报表、多 Bot 群聊、Bot 记忆/例程/技能自管理，以及可 VNC 接管的云电脑执行环境。客户端不直接分发，需自行打补丁或从 Host 获取；许可为非商业许可。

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

- 兼容 OpenAI 与 Anthropic 协议，6 个场景模型路由、每路最多 8 个备用自动切换
- 六端客户端连接同一 Host，桌面端支持增量自动更新
- Bot 具备记忆、例程、技能编写、创建新 Bot 等自管理能力
- 内置 Linux 桌面容器，Bot 操作可经 VNC 实时查看与接管

## 适用场景

- 在自己服务器上部署私有 AI 助手，数据留在本地
- 手机与电脑之间接力处理对话和任务
- 给 Bot 配置云电脑执行命令和操作图形界面

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  部署在你自己服务器上的私有 AI 助手：数据留在本地，模型自己选，网页、桌面和手机随时接力。
> L35: - **模型自己选**：兼容 OpenAI Chat Completions、OpenAI Responses 和 Anthropic Messages，接哪家服务、用哪个模型由你决定。
> L48: - **六端覆盖**：网页、Mac、Windows、Linux（x64 / arm64）、安卓和 iOS 连同一台 Host，电脑上布置的任务可以在手机上接着看。

## 星数曲线

```mermaid
xychart-beta
    title "hongfaqiu/rokbot 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 50 --> 284
    line [69, 132, 195, 215, 237, 252, 265]
```

2026-11-28 69 → 2026-12-05 265（+196）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `659cbcf2565e` · [字段定义](../../DATASET.md)*
