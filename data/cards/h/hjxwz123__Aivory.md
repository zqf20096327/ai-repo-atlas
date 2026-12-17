# hjxwz123/Aivory

⭐ 124 · Go · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/hjxwz123/Aivory) · [官网](https://docs.aivorygo.com) · 个人维护 · 中文 README

**自托管 AI 工作区：个人与团队的对话、研究、知识库与协作平台**

以 Docker 部署的自托管 AI 工作区，将多模型对话、引用来源的深度研究、知识库、文件与团队协作集中在一处，数据存于用户自己的服务器。服务器为 Go 单容器，客户端含 React 19 Web（PWA）与 Electron 桌面应用；桌面 Work mode 基于 Pi SDK 构建编码代理，支持计划审批、Git、终端与检查点。部署分个人档（SQLite）与完整档（PostgreSQL+Redis+Qdrant），多通道按优先级与权重路由并在失败时转移。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型接入与多通道路由：按优先级与权重排序，输出前失败自动转移到下一通道
- 深度研究结论交叉核验并标注 confirmed/disputed/unverified，知识库回答引用所用片段
- 桌面 Work mode 代理：计划先行、逐工具审批、可展开工具调用与 Git diff
- 团队管理台：计划、积分、兑换码、支付、配额、用量分析与审计日志

## 适用场景

- 个人或团队在自己的服务器上部署多模型对话与研究平台
- 为团队搭建带知识库引用与权限管理的 AI 工作区
- 在桌面上用代理模式读写项目文件并查看 Git diff

## 场景标签

`聊天机器人` `RAG` `知识库管理` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: **A self-hosted AI workspace for individuals and teams.** Conversations, research, knowledge bases, files, and team
> L31:  Connect OpenAI Chat and Responses, Anthropic, Gemini, DeepSeek, or any OpenAI-compatible endpoint. Channels are or
> L77: - Deep research: several rounds of searching, reading, and reflecting. Conclusions are cross-checked and labeled co

## 星数曲线

```mermaid
xychart-beta
    title "hjxwz123/Aivory 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-28", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 116 --> 125
    line [119, 118, 117, 123, 124, 124]
```

2026-11-18 119 → 2026-12-17 124（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `db6866b0ed2e` · [字段定义](../../DATASET.md)*
