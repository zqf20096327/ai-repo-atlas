# hjxwz123/Aivory

⭐ 124 · Go · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/hjxwz123/Aivory) · [官网](https://docs.aivorygo.com) · 个人维护 · 中文 README

**自托管 AI 工作区：对话、研究、知识库与团队协作一体**

面向个人和团队的自托管 AI 工作区，将对话、深度研究、知识库、文件与团队协作整合在同一平台。Go 服务端提供模型路由（按优先级与权重的通道故障转移）、RAG、工具调用、计费与管理后台；桌面端 Work mode 是可读写文件、运行命令、执行 Git 操作的 agent。部署分个人档（SQLite）与完整档（PostgreSQL+Redis+Qdrant），Apache 2.0 许可，个人与商业使用免费，无需许可密钥。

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

- 多模型接入与按优先级/权重排序的通道故障转移
- 深度研究将结论标注为已确认、有争议或未验证并引用来源
- 持久化 Python 沙箱生成报告、表格、演示文稿等文件
- 桌面 Work mode 提供计划审批、Git diff、终端与检查点

## 适用场景

- 团队在自有服务器上部署统一的 AI 对话与研究平台
- 让 agent 在项目目录中编辑代码并审查每一步变更
- 把常用文档建成知识库并让回答引用出处

## 场景标签

`模型网关` `RAG` `聊天机器人` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L20: **A self-hosted AI workspace for individuals and teams.** Conversations, research, knowledge bases, files, and team
> L34:  Connect OpenAI Chat and Responses, Anthropic, Gemini, DeepSeek, or any OpenAI-compatible endpoint. Channels are or
> L80: - Deep research: several rounds of searching, reading, and reflecting. Conclusions are cross-checked and labeled co
> L118: - **Work mode agent:** the desktop agent runtime is built on the Pi SDK (`@earendil-works/pi-coding-agent` and `@e

## 星数曲线

```mermaid
xychart-beta
    title "hjxwz123/Aivory 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 116 --> 126
    line [119, 118, 117, 123, 124, 125, 124, 124]
```

2026-11-27 119 → 2026-12-26 124（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `75e11617fd37` · [字段定义](../../DATASET.md)*
