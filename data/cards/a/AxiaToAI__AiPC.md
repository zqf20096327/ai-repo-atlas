# AxiaToAI/AiPC

⭐ 42 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/AxiaToAI/AiPC) · [官网](https://aipc.sysik.mom) · 组织维护

**让 AI agent 通过 MCP 接管本地电脑的 151 工具套件**

本地运行的 MCP 工具包，通过 stdio 向兼容的 AI agent 客户端暴露 151 个工具，覆盖窗口观察、UI 元素检查、截图/视觉差异、浏览器操作、文件读写搜索、Python/JSON 等数据转换、进程诊断与受控终端。附 Windows 桌面端 AiPC Studio 做工具发现与配置预览，内置 1,719 个模型 ID 与 63 个客户端记录的离线注册表；提供 Full/Compact/Minimal 等工具档位以削减 schema token。本身不托管模型，不要求云 AI 订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 151 个带输入 schema 与风险分级的 MCP 工具，分 7 个工具族
- 语义 UI 文本快照路径，供无图像输入的客户端使用
- 离线模型/客户端注册表含 1,719 个模型 ID 与 63 条客户端记录
- 多档位工具 profile，Minimal 档约削减 92% schema token

## 适用场景

- 让 Claude Code/Cursor 等 MCP 客户端观察并操作本地桌面应用
- 通过 agent 自动化浏览器与文件工作区任务
- 为 IDE 配置本地 stdio MCP 服务器以读写代码与检查工程

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L21: AiPC bridges an AI agent and its operator's computer through the **Model Context Protocol (MCP)**. Instead of descr
> L23: AiPC runs locally. Its desktop interface is an operator workspace, while the separate MCP worker serves connected c

## 星数曲线

```mermaid
xychart-beta
    title "AxiaToAI/AiPC 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-25"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-12-12 42 → 2026-12-25 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `398895b47767` · [字段定义](../../DATASET.md)*
