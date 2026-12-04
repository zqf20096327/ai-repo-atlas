# qlqqs/ROOMusic

⭐ 23 · Go · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/qlqqs/ROOMusic) · [官网](https://roomusic.org) · 个人维护 · 中文 README

**自托管音乐串流服务器：AI 管家整理曲库资料**

以 Docker 部署的自托管音乐库服务器，提供串流播放、多端投放（DLNA/AirPlay/Cast/SlimProto/OpenSubsonic）与逐行歌词。整理方面可从 MusicBrainz 等开放资料库补全专辑资料，接入用户自己的模型服务后由模型判断歧义项，每项修改附依据且可单条或整批撤销；内置 MCP 服务与对话管家，可查询曲库、放歌、改资料。不配模型时听歌、扫描与标签补全照常可用。后端 Go，数据库 PostgreSQL 18。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动整理的修改附依据，支持单条或整批撤销
- 内置 MCP 服务，可经 Claude Code 等客户端查询和修改曲库
- 服务器串流前应用参数均衡与卷积，支持多台 Squeezelite 编组同步
- 提供 OpenSubsonic 兼容接口，Subsonic 客户端可接入

## 适用场景

- 在 NAS 上自建音乐库并让 AI 补全专辑资料
- 把音乐串流到客厅音箱、手机和 DLNA/Cast 设备
- 通过对话让管家整理曲库或遥控播放

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5:  你的私人 AI 音乐管家与串流服务
> L162: 不配模型也能正常用：听歌、扫描，以及按标签和开放资料库的自动补全都照常进行；要在几种可能里挑一种的，程序不猜，保持原样，配了模型再交给模型。

## 星数曲线

```mermaid
xychart-beta
    title "qlqqs/ROOMusic 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-04"]
    y-axis "stars" 12 --> 24
    line [13, 23]
```

2026-12-03 13 → 2026-12-04 23（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `ad59854384c7` · [字段定义](../../DATASET.md)*
