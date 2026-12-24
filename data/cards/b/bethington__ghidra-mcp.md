# bethington/ghidra-mcp

⭐ 6,563 · Java · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/bethington/ghidra-mcp) · 个人维护

**为逆向工程师提供接入 AI 客户端的 Ghidra MCP 服务器（229 个工具）**

以 MCP 服务器形式桥接 Ghidra 逆向工程与 AI 客户端：由 Ghidra 扩展（GUI 内 HTTP 服务）加 Python 桥接器两部分组成，暴露 229 个 MCP 工具，覆盖反编译、调用图、P-code 仿真、调试器集成、重命名/类型/注释写入、批量操作与跨二进制文档传播。支持 GUI 与 headless 两种运行方式、命名约定强制（自动修正/警告/拒绝三级）、Ghidra Server 协作集成，可 Docker 部署用于 CI/CD。需要 Ghidra 12.2、Java 25 与 uv；桥接器为当前唯一的 MCP 接入形态，原生服务器尚未发布。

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

- 229 个 MCP 工具，含读操作与重命名、类型、注释等写操作
- P-code 仿真与 16 个 /debugger/* 实时调试器端点（GUI 插件）
- 工具层命名约定强制：Auto-fix / Warn / Reject 三级
- SHA-256 函数哈希匹配实现跨二进制版本文档传播

## 适用场景

- 让 AI 客户端直接读取和标注 Ghidra 中打开的二进制
- 批量整理大型逆向工程的命名、类型与注释规范
- headless/Docker 环境下对二进制做自动化批量分析
- 多用户通过 Ghidra Server 共享并版本管理逆向工程成果

## 场景标签

`网络安全` `AI 助手` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L25: A production-ready Model Context Protocol (MCP) server that bridges Ghidra's powerful reverse engineering capabilit
> L33: > **You need both.** The extension serves HTTP from inside Ghidra; the bridge is
> L87: - **229 MCP tools** — 3x more than any competing implementation. Not just read operations — full write access for r

## 星数曲线

```mermaid
xychart-beta
    title "bethington/ghidra-mcp 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 6308 --> 6586
    line [6331, 6359, 6373, 6383, 6388, 6395, 6406, 6412, 6422, 6434, 6445, 6449, 6460, 6472, 6480, 6487, 6495, 6498, 6500, 6501, 6514, 6521, 6529, 6535, 6541, 6550, 6563]
```

2026-11-25 6,331 → 2026-12-24 6,563（+232）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `b848544da71c` · [字段定义](../../DATASET.md)*
