# bethington/ghidra-mcp

⭐ 6,487 · Java · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/bethington/ghidra-mcp) · 个人维护

**为 AI 客户端提供 227 个 MCP 工具的 Ghidra 逆向工程桥接服务器**

由 Ghidra 扩展与 Python MCP bridge 组成的双层架构：扩展在 Ghidra 内以 HTTP 提供服务，bridge 作为 MCP 服务器与 AI 客户端对接，共 227 个工具覆盖反编译、调用图、P-code 模拟、调试器、批量重命名与跨版本文档传播。工具层内置命名约定执行（自动修复/警告/拒绝三级）。需 Ghidra 12.2 与 Java 25，扩展仅加载于对应精确版本；原生无 bridge 的 MCP 服务器尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 227 个 MCP 工具，含写操作、P-code 模拟与 16 个调试器端点
- 工具层强制命名/类型/文档约定（Auto-fix/Warn/Reject 三级）
- SHA-256 函数哈希匹配实现跨二进制版本文档自动传播
- 支持 headless 运行与 Docker，可用于 CI/CD

## 适用场景

- 让 AI 客户端直接调用 Ghidra 完成反编译与函数文档化
- 批量重命名/注释/类型标注并保证跨会话命名一致
- 在无 GUI 的 CI/CD 环境自动运行二进制分析
- 对接共享 Ghidra Server 做多用户协作与版本控制

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L25: A production-ready Model Context Protocol (MCP) server that bridges Ghidra's powerful reverse engineering capabilit
> L34: > the MCP server your AI client talks to. The bridge is current and supported.
> L117: - **Full MCP Compatibility** — Complete implementation of Model Context Protocol

## 星数曲线

```mermaid
xychart-beta
    title "bethington/ghidra-mcp 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 6197 --> 6505
    line [6222, 6231, 6238, 6255, 6262, 6274, 6287, 6304, 6316, 6325, 6331, 6359, 6373, 6383, 6388, 6395, 6406, 6412, 6422, 6434, 6445, 6449, 6460, 6472, 6480]
```

2026-11-13 6,222 → 2026-12-12 6,480（+258）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `720ceb444aa1` · [字段定义](../../DATASET.md)*
