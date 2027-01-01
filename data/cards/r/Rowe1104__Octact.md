# Rowe1104/Octact

⭐ 41 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Rowe1104/Octact) · 个人维护 · 中文 README

**让 AI agent 远程操控多台 Windows/Linux 主机的 MCP 服务器**

用 Go 编写的多主机远程控制与 MCP/Skills 服务器，覆盖 Windows 与 Linux。以主机别名为单位统一管理可信机器，支持局域网与内嵌 EasyTier 组网、TLS 1.3 与 256 位访问密钥认证，无需云账号。提供桌面版与无头 CLI 两种形态，向 AI 客户端暴露 23 个 MCP 工具（主机查询、命令执行、文件传输、进程/终端、TCP 转发、GUI 操作、审计）与 5 个可选 Skills，另含 Computer Use 辅助工具。README 提示无逐操作审批与目录限制，仅限自有或获授权设备使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 23 个 MCP 工具、3 个资源、4 个 prompt 与 5 个可选 Skills
- LAN 优先、内嵌 EasyTier 组网，TLS 1.3 加证书指纹固定与 256 位访问密钥
- Desktop 与静态 CLI 双形态，Linux 静态 CLI 无图形库依赖
- 内置 Orca/Claude Code/Codex/Cursor/Antigravity 一键 MCP 接入配置

## 适用场景

- 让 agent 在 Linux 机器上跑构建、查日志并在 Windows 应用中检查结果
- 通过自然语言跨主机执行命令、传输文件并事后校验
- 授权 agent 检查窗口、截屏并操作远程桌面
- 脚本化重复性多机运维任务（健康检查、服务诊断、跨机部署）

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L36: **MCP** lets an assistant query hosts, transfer files and operate available windows. The **CLI** lets you check the
> L105:  Current main branch · 23 tools, 3 resources, 1 resource template, 4 prompts and 5 optional Skills

## 星数曲线

```mermaid
xychart-beta
    title "Rowe1104/Octact 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 28 --> 42
    line [29, 40, 41]
```

2026-12-30 29 → 2027-01-01 41（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0ae01cda7fc8` · [字段定义](../../DATASET.md)*
