# HappyZK/boomflow-cadence-mcp

⭐ 4 · Go · MIT · 推送 2026-12-02 · [GitHub](https://github.com/HappyZK/boomflow-cadence-mcp) · 个人维护 · 中文 README

**让 AI agent 检查与自动化 Cadence 原理图和 PCB 的 MCP 服务器**

以 Go 编译的零依赖单二进制 MCP 服务器，在 OrCAD Capture（Tcl/DBO）与 Allegro PCB Editor（SKILL）内安装通用桥接脚本，使 AI 客户端通过 MCP JSON-RPC 读取原理图/板级信息、执行 Tcl/SKILL 脚本、备份并验证保存设计。仅绑定 127.0.0.1，使用每会话随机 token 与 HMAC-SHA256 认证，支持只读模式；内置 Cadence DBO/SKILL 文档资源。仅支持 Windows 平台的指定 Cadence SPB 版本。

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

- 零依赖单二进制，无需 Node.js/Python/npm
- 提供 inspect/eval/backup/save 等共 11 个 MCP 工具，覆盖 Capture 与 Allegro
- 回环绑定 + 每会话随机 token + HMAC-SHA256 认证 + 只读模式
- 内嵌 DBO 与 SKILL 速查表资源与安全编辑工作流提示模板

## 适用场景

- 让 AI 助手批量检查和修改打开的 OrCAD 原理图
- 汇总 Allegro 板的 DRC 错误与未放置器件
- 在只读审计模式下让 AI 审阅设计

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12: `boomflow-cadence-mcp` is a **zero-dependency, single-binary MCP server** that lets AI coding and hardware agents (
> L35:         │  MCP (JSON-RPC 2.0 over stdio)

## 星数曲线

```mermaid
xychart-beta
    title "HappyZK/boomflow-cadence-mcp 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-11"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-06 3 → 2026-12-11 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `9ed4e8fd7f35` · [字段定义](../../DATASET.md)*
