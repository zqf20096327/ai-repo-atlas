# prasenjeet-symon/ogcode

⭐ 150 · Go · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/prasenjeet-symon/ogcode) · [官网](https://ogcode.in) · 个人维护

**本地优先的开源编码 agent 环境：在浏览器中编辑仓库并完成任务**

单个 Go 二进制 + Web UI 的编码 agent，在本机运行并打开于浏览器（默认端口 9595）。核心机制：agentic loop memory——把长会话压缩为简短笔记、每轮只召回所需内容，以控制 token 消耗；并维护代码库索引地图逐层定位文件与行号。权限分 Ask/Auto/Yolo 三档，改动以 git diff 呈现待审查。支持 Anthropic/OpenAI/xAI/OpenRouter 及本地 Ollama，无账号，使用自有模型 key。默认回传使用事件且暂不可关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agentic loop memory：会话压缩为笔记按轮召回，长会话保持短上下文
- 代码库索引地图，从文件夹层级定位到具体文件与行号，AGENTS.md 分包规则
- Ask/Auto/Yolo 三档权限模式与 deny 规则
- 读取 PDF/Word/Excel，可经 Ogweb 扩展操作 Chrome 标签页

## 适用场景

- 在本机或服务器上让 agent 修复失败测试、审查 git diff
- 用 markdown skills 与 MCP 接入既有工作流和工具
- 在小模型或本地模型上运行编码 agent 以控制成本
- 搭建 AGENTS.md 分包规则约束 monorepo 中的代码修改

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: **Ogcode is an open-source coding agent powered by agentic loop memory.** It runs on your machine, opens in your bro
> L103: Most agents re-send the whole conversation every turn: every file, every failed attempt, every aside. Ogcode keeps
> L76: Markdown skills teach it your workflows, and MCP connects the tools you use. Skills and MCP

## 星数曲线

```mermaid
xychart-beta
    title "prasenjeet-symon/ogcode 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 147 --> 151
    line [148, 149, 150, 150]
```

2026-11-26 148 → 2026-12-25 150（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9882c6a1fc27` · [字段定义](../../DATASET.md)*
