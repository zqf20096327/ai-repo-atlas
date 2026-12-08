# hongfaqiu/rokbot

⭐ 285 · JavaScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/hongfaqiu/rokbot) · [官网](https://rokbot.cosfoc.com) · 个人维护 · 中文 README

**私有部署的自托管 AI 助手方案，六端接入自己的 Host**

由 Host（Docker Compose 部署，含 Bot 执行用的 Linux 桌面容器）与多端客户端组成的自托管 AI 助手方案：对话、文件、配置与 API Key 存本地数据卷，模型服务自选，兼容 OpenAI Chat Completions / Responses 与 Anthropic Messages 三种接口格式，7 个场景路由可各配模型与最多 8 个备用模型。支持网页、macOS、Windows、Linux、Android、iOS 及社区维护的鸿蒙 NEXT 客户端，通过补丁工具从官方原版安装包生成，用 6 位配对码接入。提供流式语音通话、本地画布、输入建议、定时任务、多用户隔离与用量统计；许可为 Noncommercial License 1.0，仓库不分发安装包。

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

- Docker Compose 部署 Host，数据与 API Key 存本地数据卷，兼容三种模型接口格式
- 六端客户端经补丁工具从官方原版安装包生成，配对码接入同一 Host
- 7 个场景模型路由、最多 8 个备用模型自动切换、热重载
- 流式分句预取 TTS 语音通话、本地托管画布、多用户三档 Box 模式

## 适用场景

- 在自家服务器上搭一个数据不出本地的私人 AI 助手
- 手机、电脑、网页多端接力使用同一个 Bot
- 家庭或小团队多用户共用一台 Host 并按人分配权限与算力配额

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  部署在你自己服务器上的私有 AI 助手：数据留在本地，模型自己选，网页、桌面和手机随时接力。
> L41: |模型服务的 API Key|兼容 OpenAI Chat Completions、OpenAI Responses 或 Anthropic Messages 的任意服务|
> L181: - **模型自己选**：兼容 OpenAI Chat Completions、OpenAI Responses 和 Anthropic Messages，接哪家服务、用哪个模型由你决定。

## 星数曲线

```mermaid
xychart-beta
    title "hongfaqiu/rokbot 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 48 --> 306
    line [69, 132, 195, 215, 237, 252, 265, 279, 285, 285]
```

2026-11-28 69 → 2026-12-08 285（+216）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `58f50a0f26c9` · [字段定义](../../DATASET.md)*
