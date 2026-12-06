# xusenlin/workavera

⭐ 61 · TypeScript · Apache-2.0 · 推送 2026-11-20 · [GitHub](https://github.com/xusenlin/workavera) · [官网](https://workavera.com) · 个人维护 · 中文 README

**自托管 AI 团队工作区：会话、知识、任务与文档整合一处**

面向自由职业者与小团队的 Go 编写自托管工作区，单二进制内置 Web 应用与数据库，一个 docker run 或一次下载即可运行。功能覆盖看板项目、文档、日历、稍后读、文件资源与联系人，Chat 中的助手按用户账号权限操作工作区：搜索、创建任务/事件/文档、回答文档内容问题。可选 Sandbox 提供独立 Linux 环境，让助手运行命令与 Python/Node 脚本处理文件。支持接入自有模型或本地模型，并可通过 MCP 连接外部客户端。处于 0.x 早期阶段，升级前需备份数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制纯 Go 实现，内置 Web 应用与数据库，docker run 一条命令运行
- AI 助手按账号权限操作工作区：创建任务、事件、文档并展示每一步
- Sandbox 沙箱让助手运行 Python/Node 脚本处理上传文件（OCR、清洗表格等）
- 开放 MCP 接入：Claude Code、Cursor 等客户端可连接工作区

## 适用场景

- 小团队在自有服务器上管理项目、文档与日程
- 让 AI 助手按自然语言创建任务、整理文件、总结订阅内容
- 上传 PDF/Office 文件并就内容向助手提问
- 接入本地模型实现数据不出内网的私有部署

## 场景标签

`编码 Agent` `AI 助手` `文档问答` · 领域:编码与开发

## 证据(README 行号)

> L13: Workavera is a workspace for freelancers and small teams: plan projects, write documents, keep a calendar, save thi
> L28: - **An assistant that does the work, not just talks about it.** Most self-hosted AI tools are either a chat window 
> L31: - **Simple to run.** Written in pure Go with no CGO, Workavera ships as one self-contained binary with the web app 

## 星数曲线

```mermaid
xychart-beta
    title "xusenlin/workavera 星数(近 9 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-20", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 57 --> 64
    line [63, 58, 60, 59, 60, 61, 60, 61, 61]
```

2026-11-06 63 → 2026-12-06 61（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `cc06aa1fcdf1` · [字段定义](../../DATASET.md)*
