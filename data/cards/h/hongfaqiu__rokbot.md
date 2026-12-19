# hongfaqiu/rokbot

⭐ 336 · JavaScript · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/hongfaqiu/rokbot) · [官网](https://rokbot.cosfoc.com) · 个人维护 · 中文 README

**自托管私有 AI 助手服务，六端客户端接力使用**

由 Host 与客户端两部分组成：Host 以 Docker Compose 部署在用户自己的服务器上，内置供 Bot 执行任务的 Linux 桌面容器；客户端覆盖网页、macOS、Windows、Linux、Android、iOS（另有社区维护的 HarmonyOS NEXT 版）。模型服务由用户自选，兼容 OpenAI Chat Completions、OpenAI Responses 与 Anthropic Messages 三种接口格式；支持 7 个场景的模型路由与最多 8 个备用模型自动切换、多用户隔离、流式语音通话、本地画布托管与任务进度展示。客户端安装包不由本仓库分发，需用补丁工具从官方原版安装包自行生成。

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

- Host 以 Docker 部署在自有服务器，数据与 API Key 存本地数据卷
- 兼容 OpenAI 与 Anthropic 接口格式，7 个场景路由各可指定模型，主模型故障自动切备用
- 流式语音通话：分句预取 TTS、VAD 滞回与麦克风 AGC
- 多用户三档 Box 模式（shared/per-user/advanced）与权限隔离

## 适用场景

- 在自己服务器上部署私有 AI 助手，数据不出本机
- 手机、电脑、网页多端接力使用同一个 Bot
- 家庭或小团队多人共用一台 Host 并互相隔离
- 为 Bot 配置语音通话、定时任务与主动问候

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L22:  部署在你自己服务器上的私有 AI 助手：数据留在本地，模型自己选，网页、桌面和手机随时接力。
> L34:  RokBot 由两部分组成：跑在你自己机器上的 **Host**（Docker，含 Bot 干活用的 Linux 桌面），和连接它的**客户端**（网页、桌面、手机）。下面三步从零走到和第一个 Bot 对话，中途不用翻别的文档。
> L183: - **模型自己选**：兼容 OpenAI Chat Completions、OpenAI Responses 和 Anthropic Messages，接哪家服务、用哪个模型由你决定。

## 星数曲线

```mermaid
xychart-beta
    title "hongfaqiu/rokbot 星数(近 19 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 43 --> 359
    line [69, 132, 195, 215, 237, 252, 265, 279, 285, 301, 311, 313, 316, 315, 318, 327, 329, 331, 333]
```

2026-11-28 69 → 2026-12-19 333（+264）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1c05e089f7c7` · [字段定义](../../DATASET.md)*
