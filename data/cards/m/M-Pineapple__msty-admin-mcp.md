# M-Pineapple/msty-admin-mcp

⭐ 15 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/M-Pineapple/msty-admin-mcp) · [官网](https://glama.ai/mcp/servers/M-Pineapple/msty-admin-mcp) · 个人维护

**让已用的 AI 应用管理 Msty Studio 本地模型的 MCP 服务器**

面向 Msty Studio 用户的 MCP 服务器，提供 54 个工具：读取芯片与内存后推荐适配的本地模型、在 Studio 的 Local AI 中安装并制作调参副本、并排对比模型与运行 Bloom 行为评估、查看健康/用量/成本统计，以及把 persona 与 prompt 写入 Studio。默认只读，写入需确认、开启环境变量、Studio 关闭并先备份。非官方社区项目，Windows/Linux 上 persona 写入暂被拒绝。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 54 个 MCP 工具覆盖模型推荐、安装、调参、评估与用量统计
- 写入默认关闭：需 confirm、环境变量开关、Studio 关闭且先备份
- 本地模型可将难题移交 Cursor、Grok 或 Claude 并在同一聊天中返回答案
- 凭据列恒读 NULL，密钥对 AI 隐藏

## 适用场景

- 让 Claude Desktop 或 Cursor 用自然语言帮我挑选和安装本地模型
- 对比多个本地模型在同一提示下的表现
- 把 persona 和 prompt 安全导入 Msty Studio
- 查看各模型近 7 天的用量、速度与成本

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L28: Msty Studio lets you run AI models privately on your own Mac. Msty Admin MCP lets the AI app you already use, such 
> L80: Once the server is added to your AI app, ask as you normally would. You never need to name a tool, because the AI p
> L159: Msty Studio users who want their usual AI app to help choose, test and organise their local models, and who want l

## 星数曲线

```mermaid
xychart-beta
    title "M-Pineapple/msty-admin-mcp 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-04 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8ed51da83a99` · [字段定义](../../DATASET.md)*
