# bethington/ghidra-mcp

⭐ 6,595 · Java · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/bethington/ghidra-mcp) · 个人维护

**为 AI 客户端提供 Ghidra 逆向工程能力的 MCP 服务器**

以 Ghidra 扩展 + Python MCP 桥接两层结构运行：扩展在 Ghidra 内提供 HTTP 服务，桥接进程作为 MCP 服务器供 AI 客户端调用，共暴露 229 个工具，覆盖反编译、调用图、P-code 模拟、调试器、脚本执行、批量重命名与跨版本文档传播。支持 GUI 与 headless 两种模式及 Docker 部署，面向做二进制逆向的工程师与 AI agent 工作流。限制：扩展仅加载对应精确 Ghidra 版本，本地 MCP 服务器尚未发布，需经由桥接。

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

- 229 个 MCP 工具，含写入操作（重命名、类型标注、注释、结构创建）
- 约定强制执行：自动修正/警告/拒绝三级命名与类型规范
- P-code 模拟与 16 个 /debugger/* 实时调试端点
- headless 服务器与 Docker 部署支持 CI/CD 流水线

## 适用场景

- 让 AI 客户端读取并文档化 Ghidra 中打开的二进制函数
- 批量重命名、注释与类型标注多个二进制版本
- 在 CI/CD 中以 headless/Docker 方式自动运行二进制分析

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L26: A production-ready Model Context Protocol (MCP) server that bridges Ghidra's powerful reverse engineering capabilit
> L34: > **You need both.** The extension serves HTTP from inside Ghidra; the bridge is
> L118: - **Full MCP Compatibility** — Complete implementation of Model Context Protocol

## 星数曲线

```mermaid
xychart-beta
    title "bethington/ghidra-mcp 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 6375 --> 6615
    line [6395, 6406, 6412, 6422, 6434, 6445, 6449, 6460, 6472, 6480, 6487, 6495, 6498, 6500, 6501, 6514, 6521, 6529, 6535, 6541, 6550, 6563, 6568, 6571, 6575, 6586, 6595]
```

2026-12-01 6,395 → 2026-12-30 6,595（+200）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `cc522d612b6e` · [字段定义](../../DATASET.md)*
