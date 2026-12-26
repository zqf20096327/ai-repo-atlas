# 0PeterAdel/free-device-to-mcp

⭐ 9 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/0PeterAdel/free-device-to-mcp) · [官网](https://0peteradel.github.io/free-device-to-mcp/) · 个人维护

**自托管 MCP 桥，把 ChatGPT 接到本机执行命令与读文件**

自托管的 Model Context Protocol 桥接器，将 ChatGPT 连接到用户自己的 Linux 计算机：终端命令执行、项目文件读取、屏幕截图请求、长任务管理与本地审批。以现有助手为推理层、本机为执行层，无需额外模型 API key；远程连通通过分配的 ngrok HTTPS 端点，本地 OAuth 配对。支持工作区组织、文件/屏幕权限大小上限与撤销。当前为实验状态，仅 Linux 桌面有完整安装路径，Claude 等 MCP 客户端尚不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 终端命令本地审批执行，含异步长任务与中断恢复
- 授权文件夹内文件读取（分块传输，上限 100 MiB）与 Wayland 截图请求
- 使用现有 ChatGPT 订阅作推理层，无需额外模型 API key
- 提供 freemcp CLI 管理桥的启停、状态与日志

## 适用场景

- 让 ChatGPT 在我的电脑上跑项目测试并取回结果
- 通过助手读取已授权项目文件夹内的文件
- 远程请求截图查看桌面状态

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  An open-source, self-hosted Model Context Protocol (MCP) bridge that connects ChatGPT to your own computer — run te
> L34: Use your existing assistant as the reasoning layer and your own computer as the execution layer. No separate model 
> L143: |Platform / provider|Status|

## 星数曲线

```mermaid
xychart-beta
    title "0PeterAdel/free-device-to-mcp 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-26"]
    y-axis "stars" 2 --> 10
    line [3, 6, 7, 9, 9]
```

2026-12-05 3 → 2026-12-26 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2789b055f0e8` · [字段定义](../../DATASET.md)*
