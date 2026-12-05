# hongfaqiu/rokbot

⭐ 265 · JavaScript · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/hongfaqiu/rokbot) · [官网](https://rokbot.cosfoc.com) · 个人维护 · 中文 README

**自托管的私有 AI 助手方案：数据本地化、模型自选、六端接入**

由两部分组成的私有部署 AI 助手：跑在用户自己服务器上的 Docker Host（含供 Bot 干活用的 Linux 执行桌面），以及网页、macOS、Windows、Linux、安卓、iOS 六端客户端。用户在管理页接入兼容 OpenAI/Anthropic 接口格式的任意模型服务，配置 7 个场景路由与备用模型切换。支持多用户隔离与三档 Box 分配模式、流式语音通话、生图、画布托管、用量统计与多 Bot 群聊。客户端不随仓库分发，需用补丁工具从官方原版安装包自行生成；许可为 Noncommercial License 1.0。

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

- Host 以 Docker Compose 自托管，数据与 API Key 存本地数据卷，全端关闭遥测
- 兼容 OpenAI Chat Completions / Responses 和 Anthropic Messages 接口格式，7 个场景模型路由、每条最多 8 个备用模型
- 多用户隔离：邀请链接、细粒度权限、shared/per-user/advanced 三档 Box 模式
- 流式分句预取 TTS 语音通话、Bot 生成并由 Host 托管的画布页面

## 适用场景

- 在自己的服务器上搭建不依赖云端的 AI 助手
- 团队或家庭多人共用一台 Host 并隔离各自数据
- 在手机与电脑之间接力查看 Bot 执行的任务
- 为语音交互场景配置实时 TTS 通话

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  部署在你自己服务器上的私有 AI 助手：数据留在本地，模型自己选，网页、桌面和手机随时接力。
> L31:  RokBot 由两部分组成：跑在你自己机器上的 **Host**（Docker，含 Bot 干活用的 Linux 桌面），和连接它的**客户端**（网页、桌面、手机）。下面三步从零走到和第一个 Bot 对话，中途不用翻别的文档。
> L40: |模型服务的 API Key|兼容 OpenAI Chat Completions、OpenAI Responses 或 Anthropic Messages 的任意服务|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `fd1b730dceca` · [字段定义](../../DATASET.md)*
