# hongfaqiu/rokbot

⭐ 329 · JavaScript · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/hongfaqiu/rokbot) · [官网](https://rokbot.cosfoc.com) · 个人维护 · 中文 README

**自部署私有 AI 助手：六端接入、数据留本地的 Bot 服务器**

由 Host（Docker 部署的服务端，含 Bot 执行用 Linux 桌面容器）与网页、macOS、Windows、Linux、安卓、iOS 客户端组成的私有 AI 助手方案，数据与 API Key 存本地。模型侧兼容 OpenAI Chat Completions、OpenAI Responses 与 Anthropic Messages 三种接口格式，支持 7 个场景路由、备用模型自动切换、流式语音通话、输入建议、生图、本地托管画布与用量统计。多用户支持共享/每用户/进阶三档 Box 模式与配对码接入。客户端不直接分发安装包，需用仓库补丁工具从官方原版生成；许可证为非商业许可。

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

- Docker Compose 一键部署 Host，对话与 API Key 全部存本地数据卷
- 兼容 OpenAI/Anthropic 三种接口格式，7 场景路由每路最多 8 个备用模型
- 流式分句 TTS 语音通话、输入建议、行内补全与 Host 托管画布
- 网页/桌面/安卓/iOS 六端共用一台 Host，配对码接入与多用户隔离

## 适用场景

- 在自己服务器上搭一个数据不出本地的私人 AI 助手
- 团队成员各自使用独立 Bot、记忆与设备，管理员统一管权限
- 手机和电脑接力使用同一个 Bot 与任务进度

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  部署在你自己服务器上的私有 AI 助手：数据留在本地，模型自己选，网页、桌面和手机随时接力。
> L41: |模型服务的 API Key|兼容 OpenAI Chat Completions、OpenAI Responses 或 Anthropic Messages 的任意服务|
> L180: - **数据在自己的机器上**：Host 和执行桌面以 Docker 跑在你的服务器上，对话、文件、配置和 API Key 都存在本地数据卷，全端关闭遥测。

## 星数曲线

```mermaid
xychart-beta
    title "hongfaqiu/rokbot 星数(近 16 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 44 --> 352
    line [69, 132, 195, 215, 237, 252, 265, 279, 285, 301, 311, 313, 316, 315, 318, 327]
```

2026-11-28 69 → 2026-12-16 327（+258）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `a7da79bc54fc` · [字段定义](../../DATASET.md)*
