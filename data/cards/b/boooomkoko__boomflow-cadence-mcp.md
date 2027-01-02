# boooomkoko/boomflow-cadence-mcp

⭐ 28 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/boooomkoko/boomflow-cadence-mcp) · 个人维护 · 中文 README

**让 AI agent 检查和自动化 Cadence 原理图与 PCB 的 MCP 服务器**

以 Go 编译的零依赖单二进制 MCP 服务器，通过安装在 OrCAD Capture（Tcl/DBO）和 Allegro PCB Editor（SKILL）内的通用桥接脚本，向 Claude Desktop、Claude Code、Cursor 等 MCP 客户端提供对打开中的原理图与 PCB 的检查与自动化能力：只读检查、编辑前备份、任意 Tcl/SKILL 执行、校验保存，并内置 Cadence API 工程指南资源与只读审计模式。仅支持 Windows 平台的 SPB 16.6–24.1+ 版本，需本机已安装 Cadence 软件。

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

- 零运行时依赖的单一 Go 静态二进制，无需 Node.js/Python/npm
- Capture 与 Allegro 各一个通用桥接脚本，避免逐功能硬编码桥接命令
- 多版本 SPB 发现（注册表/环境变量/盘符扫描）与多实例自动连接、端口绑定
- 安全机制：仅绑定 127.0.0.1、每会话 256 位随机令牌 + HMAC-SHA256、--readonly 模式

## 适用场景

- 让 AI 助手从数据手册 PDF 批量更新原理图符号引脚
- 对打开的原理图做电源域与引脚复用审计
- 让 AI 总结 Allegro 板的 DRC 错误与未放置元件
- 在只读模式下让 AI 审查设计

## 场景标签

 · 领域:EDA/硬件设计自动化

## 证据(README 行号)

> L12: `boomflow-cadence-mcp` is a **zero-dependency, single-binary MCP server** that lets AI coding and hardware agents (
> L35:         │  MCP (JSON-RPC 2.0 over stdio)

## 星数曲线

```mermaid
xychart-beta
    title "boooomkoko/boomflow-cadence-mcp 星数(近 14 点)"
    x-axis ["2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 30
    line [5, 6, 9, 10, 11, 13, 15, 16, 19, 20, 23, 26, 28, 28]
```

2026-12-12 5 → 2027-01-02 28（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `d03db4a21768` · [字段定义](../../DATASET.md)*
