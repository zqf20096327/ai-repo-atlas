# hongfaqiu/rokbot

⭐ 279 · JavaScript · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/hongfaqiu/rokbot) · [官网](https://rokbot.cosfoc.com) · 个人维护 · 中文 README

**自部署的私有 AI 助手，六端接入自选模型**

以 Docker Compose 部署在自有服务器上的 AI 助手方案，由 Host（含 Bot 执行用 Linux 桌面容器）与网页、macOS、Windows、Linux、Android、iOS 六端客户端组成。通过补丁工具从官方原版安装包本地生成客户端，不发布安装包。兼容 OpenAI Chat Completions、OpenAI Responses 与 Anthropic Messages 三种接口格式的模型服务，支持 7 个场景模型路由与备用模型切换。功能含流式语音通话、定时任务、本地画布托管、输入建议、用量 CSV 报表、多用户隔离与最多 6 Bot 群聊。采用非商业许可。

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

- 兼容 OpenAI/Anthropic 接口格式，7 个场景路由各可指定模型，每路由最多 8 个备用模型
- Docker Compose 部署 Host，数据、API Key 留在本地数据卷，全端关闭遥测
- 流式分句预取 TTS 语音通话，VAD 滞回与麦克风 AGC
- 多用户隔离：shared/per-user/advanced 三档 Box 模式，跨用户访问返回 404

## 适用场景

- 在自己服务器上部署一个不依赖云端的 AI 助手
- 家庭或团队多人共用一台 Host，各用各的 Bot 和记忆
- 在手机和电脑之间接力处理 Bot 布置的任务
- 需要语音通话、生图、画布等能力的私人助手场景

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  部署在你自己服务器上的私有 AI 助手：数据留在本地，模型自己选，网页、桌面和手机随时接力。
> L40: |模型服务的 API Key|兼容 OpenAI Chat Completions、OpenAI Responses 或 Anthropic Messages 的任意服务|
> L177: - **模型自己选**：兼容 OpenAI Chat Completions、OpenAI Responses 和 Anthropic Messages，接哪家服务、用哪个模型由你决定。

## 星数曲线

```mermaid
xychart-beta
    title "hongfaqiu/rokbot 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 48 --> 300
    line [69, 132, 195, 215, 237, 252, 265, 279]
```

2026-11-28 69 → 2026-12-06 279（+210）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `fbad08ce50eb` · [字段定义](../../DATASET.md)*
