# hjxwz123/Aivory

⭐ 125 · Go · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/hjxwz123/Aivory) · [官网](https://docs.aivorygo.com) · 个人维护 · 中文 README

**给个人与团队的自托管 AI 工作台：聊天、研究、知识库与协作**

自托管的 AI 工作台，将多模型对话、深度研究、知识库、文件与团队协作集中部署在用户自己的服务器上，数据不经第三方。服务器为 Go 单容器应用（内置 Web UI 与 API），客户端含 React 19 PWA 与 Electron 桌面应用；桌面 Work mode 是可读写项目文件、运行命令、走计划审批与 Git diff 审查的编码代理，可连接服务器或独立运行。模型接入支持按优先级与权重排序的通道故障转移。部署分个人（SQLite）与完整（PostgreSQL+Redis+Qdrant）两种 profile，另有管理后台覆盖计费、配额与审计。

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

- 多模型接入：OpenAI、Anthropic、Gemini、DeepSeek 及任意 OpenAI 兼容端点，通道按优先级/权重排序并在失败前转移
- 深度研究：多轮搜索阅读反思，结论标注 confirmed/disputed/unverified，知识库回答引用所用段落
- 桌面 Work mode 编码代理：计划审批、逐工具授权、Git/文件/终端面板、检查点与 64K–512K 自动压缩
- 代码沙箱生成报告/表格/幻灯片，浏览器内预览编辑 Office 文档

## 适用场景

- 在自家服务器上为团队部署 AI 对话与知识库，数据不出内网
- 用 Work mode 代理在本地项目里做计划审批式的代码修改
- 做带来源标注的深度研究报告与引用段落的问答
- 用管理后台管理成员、套餐、额度与用量成本分析

## 场景标签

`RAG` `聊天机器人` `编码 Agent` `文档问答` · 领域:编码与开发

## 证据(README 行号)

> L20: **A self-hosted AI workspace for individuals and teams.** Conversations, research, knowledge bases, files, and team
> L114:  Aivory architecture: web, mobile, and desktop clients; a Go server with chat, routing, RAG, tools, teams, auth, b
> L128: **Requirements:** a Linux server with Docker 24 or later and the Docker Compose plugin. Use the **personal** profi

## 星数曲线

```mermaid
xychart-beta
    title "hjxwz123/Aivory 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 116 --> 126
    line [118, 117, 123, 124, 125, 124, 125, 125]
```

2026-12-04 118 → 2027-01-02 125（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8f5f59e9a13d` · [字段定义](../../DATASET.md)*
