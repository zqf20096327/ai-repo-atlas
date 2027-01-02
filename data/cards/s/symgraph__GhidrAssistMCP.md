# symgraph/GhidrAssistMCP

⭐ 834 · Java · MIT · 推送 2026-12-26 · [GitHub](https://github.com/symgraph/GhidrAssistMCP) · 个人维护

**为 Ghidra 提供 MCP 服务器的扩展，供 AI 助手调用逆向工程能力**

以 Ghidra 扩展形式实现的 MCP 服务器，通过 Model Context Protocol 向外部 AI 助手、自动化分析工具与自定义脚本暴露 Ghidra 的逆向工程功能。提供 109 个显式工具（默认启用 102 个）、6 个资源模板与 7 个预置分析 prompt，支持现代无状态 HTTP、经典 HTTP 与 SSE 三种协议，可多程序、多窗口共享服务器，带结果缓存、异步任务与实时请求日志，工具可逐项启停并持久化。需 Ghidra 12.0–12.2 与 Java 25+，提供二进制 ZIP 安装与 Gradle 源码构建，另支持 analyzeHeadless 无头模式启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 109 个显式工具覆盖函数、反汇编、引用、注释、类型、结构等 Ghidra 操作
- MCP 三种协议端点：无状态 HTTP、经典 HTTP、遗留 SSE
- 无头模式通过 analyzeHeadless 预/后脚本启动 MCP 服务器
- 工具逐项启停、持久化配置与实时请求日志

## 适用场景

- 让 AI 助手读取反编译伪代码并重命名变量、函数与类型
- 自动化脚本批量查询二进制导入导出、字符串与交叉引用
- 无头 CI 流程中通过 MCP 访问已导入的二进制

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: A powerful Ghidra extension that provides an MCP (Model Context Protocol) server, enabling AI assistants and other t
> L13: - **MCP Server Integration**: Full Model Context Protocol server implementation using official SDK

## 星数曲线

```mermaid
xychart-beta
    title "symgraph/GhidrAssistMCP 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 822 --> 835
    line [823, 824, 825, 826, 828, 829, 830, 831, 832, 834, 833, 834, 834]
```

2026-12-04 823 → 2027-01-02 834（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `711d5bf47a0d` · [字段定义](../../DATASET.md)*
