# badhope/badseed

⭐ 37 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/badhope/badseed) · [官网](https://bs.badhope.top) · 个人维护 · 中文 README

**自托管个人 AI 工作台：对话、智能体、工作区与自动化合一**

Go 单二进制 + React SPA + SQLite 的自托管 AI 助手平台，面向想在自己服务器/NAS 上运行 AI 工作流的个人用户。用户自带 OpenAI 兼容 Key 接入文本/语音/图片/搜索服务；智能体在隔离沙箱工作区中读写文件、运行命令、调用技能/MCP/LSP，并支持 SSH/Docker/WSL 远程工作区。还提供知识库混合检索、工作流 DAG、改试卷助手、多模型对比、CLI 与 Go SDK。需要 Go/Node 构建，沙箱依赖 bubblewrap，强隔离需 cgroup v2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 工作区支持文件读写、命令执行、MCP/技能/LSP 调用与快照回滚，含沙箱资源限制与提示注入隔离
- SSH/Docker/WSL 远程工作区接入，SFTP 浏览编辑与远程 PTY 终端
- 知识库 FTS5 关键词 + 可选 BYOK 向量混合检索，记忆治理与自动记忆提取
- 工作流 DAG、AI 定时简报、网页监控/RSS 触发与 13 个内置模板

## 适用场景

- 在自己的服务器上搭建带 Key 自管的 AI 对话与工作台
- 让智能体在隔离沙箱里执行代码任务并逐文件审阅改动
- 批量批改试卷并导出成绩趋势
- 用工作流定时抓取网页/RSS 生成简报

## 场景标签

`工作流自动化` `AI 助手` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L4:  把想法种下的个人 AI 工作台 一个 Go 单二进制 + React SPA 的自托管 AI 助手，把对话、智能体、工作区、自动化与教学内容装进同一套轻量界面。
> L34: - **自带 Key，按你的方式用模型**：不绑定单一厂商；文本模型、看图模型、联网搜索、语音识别与语音合成、图片生成（`/images/generations`）与实时语音对话（Realtime WebSocket）都可以接自己
> L45: |🧰 工作区 · 智能体|每用户隔离目录，**多项目工作区**（每个项目独立目录、`AGENTS.md`、策略、hooks、插件、技能、LSP 配置、索引、快照与产物；工作区项目切换器，旧项目兼容主工作区）；`ls / read 

## 星数曲线

```mermaid
xychart-beta
    title "badhope/badseed 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-27"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-12-25 37 → 2026-12-27 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `43a0b1c7b033` · [字段定义](../../DATASET.md)*
