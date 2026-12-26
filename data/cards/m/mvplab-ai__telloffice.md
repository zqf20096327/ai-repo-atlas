# mvplab-ai/telloffice

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/mvplab-ai/telloffice) · [官网](https://telloffice.com) · 组织维护

**用自然语言指挥 AI agent 编辑文档与表格的开源办公套件**

TellOffice 是一个可在本地或自建服务器运行的办公套件，包含 Docs（文字处理布局、Word 导入导出）、Sheets（114 个函数的公式、图表、Excel/CSV 导入导出）与处于 edge 镜像中的 Slides。其核心机制是：用户写下指令，AI agent 通过工具在实时文档中执行编辑，每次运行可整体保留或撤销，也支持评论向 agent 派活与人工手动编辑并存。提供 HTTP API 与 MCP server 模式（供 Claude Code、Cursor 等调用）。无账号系统，连接自有模型密钥；数据集中于 ./telloffice-data 文件夹，密钥加密存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI agent 在实时文档/表格中执行编辑，每次运行可 Keep 或 Undo
- 支持 API 密钥、ChatGPT/OpenRouter/GitHub Copilot 账号登录及 Ollama 本地模型接入
- 可作为 MCP server 供 Claude Code、Cursor 等外部 agent 使用
- 提供 HTTP API 读写文档单元格、填充模板、文件转换

## 适用场景

- 用一句指令让 agent 生成带图表和公式的预算表格
- 团队协作文档中向 agent 评论派活并逐项撤销其改动
- 自托管一个绑定自有模型密钥的私有办公套件
- 让外部 agent 通过 MCP 直接操作真实文档与表格

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **The office suite that you tell what to do.** You write an instruction. An AI agent does the work in a live documen
> L5: TellOffice is built for agents first. A person can do each thing by hand too, and other agents can use it as their o
> L7: TellOffice is open source. It runs on your computer or on your server, it has no account, and it works with the mode

## 星数曲线

```mermaid
xychart-beta
    title "mvplab-ai/telloffice 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `459857a1af93` · [字段定义](../../DATASET.md)*
