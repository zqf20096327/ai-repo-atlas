# megamen32/bezhands

⭐ 16 · Go · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/megamen32/bezhands) · [官网](https://became.bezrabotnyi.com) · 个人维护

**自托管 MCP 枢纽：让 AI 客户端控制已授权机器**

BezHands 提供 Server、Client 和 Full 三种组件：AI 客户端经 Server 校验访问并路由到已授权机器上的 Client（执行器），Full 同时包含两者。面向需要让 AI 代理操作服务器/终端的用户，支持自托管与多种集群协调模式（默认 Ordered Mesh，可选 Raft 仲裁）。提供 macOS DMG、Windows 安装器和 Unix 安装脚本；README 还给出基于 Docker cgroup 的内存占用基准及其复现脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 客户端通过 /mcp 端点连接，支持 Custom GPT Action 的 OpenAPI 导入
- 默认 Ordered Mesh 协调，可选三投票者 Raft 仲裁，分区行为有明确说明
- 提供带 SHA-256 校验的安装脚本与安装包（macOS/Windows/Linux）
- 附可复现的 Linux 容器内存基准脚本 run_memory_benchmark.sh

## 适用场景

- 让 Claude 或 ChatGPT 等客户端在远程服务器上执行命令
- 自托管场景下管理多台机器的 AI 执行权限
- 评估部署该枢纽各组件的内存占用

## 场景标签

 · 领域:AI 基础设施/远程执行

## 证据(README 行号)

> L5: Run a command on an approved machine from your AI client. BezHands Server checks access and routes the request to Be
> L7: AI client connects through BezHands Server to a Client on an approved machine

## 星数曲线

```mermaid
xychart-beta
    title "megamen32/bezhands 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-27", "2027-01-02"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-25 15 → 2027-01-02 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d469ebd30219` · [字段定义](../../DATASET.md)*
