# bethington/ghidra-mcp

⭐ 6,586 · Java · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/bethington/ghidra-mcp) · 个人维护

**面向逆向工程师的 Ghidra MCP 服务器，让 AI 客户端操控 Ghidra 分析二进制**

将 Ghidra 逆向工程能力通过 MCP 暴露给 AI 客户端的服务器：Ghidra 扩展在 GUI 内提供 HTTP 服务，Python bridge 作为 AI 客户端连接的 MCP 服务器，共 229 个工具，覆盖反编译、调用图、P-code 仿真、调试器集成、批量重命名/注释/类型创建与脚本执行。工具层内置命名与类型规范强制（auto-fix/warn/reject 三级），支持无 GUI 的 headless 模式、Docker 部署与 Ghidra Server 协作。前置依赖 Ghidra 12.2、Java 25 与 uv，扩展仅能加载对应构建版本。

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

- 229 个 MCP 工具，含写操作、P-code 仿真与实时调试器集成
- 工具层强制命名/类型/文档规范（auto-fix/warn/reject 三级）
- headless 模式与 Docker 部署，支持 CI/CD 流水线
- 基于 SHA-256 函数哈希在二进制版本间传播文档

## 适用场景

- 让 AI 客户端对二进制执行反编译、函数文档化与批量改名
- headless/Docker 环境下批量自动化分析二进制
- 连接共享 Ghidra Server 进行多用户协作逆向

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L26: A production-ready Model Context Protocol (MCP) server that bridges Ghidra's powerful reverse engineering capabilit
> L118: - **Full MCP Compatibility** — Complete implementation of Model Context Protocol

## 星数曲线

```mermaid
xychart-beta
    title "bethington/ghidra-mcp 星数(近 27 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 6369 --> 6605
    line [6388, 6395, 6406, 6412, 6422, 6434, 6445, 6449, 6460, 6472, 6480, 6487, 6495, 6498, 6500, 6501, 6514, 6521, 6529, 6535, 6541, 6550, 6563, 6568, 6571, 6575, 6586]
```

2026-11-29 6,388 → 2026-12-28 6,586（+198）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `98a08cd55b20` · [字段定义](../../DATASET.md)*
