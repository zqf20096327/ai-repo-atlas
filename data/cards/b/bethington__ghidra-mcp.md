# bethington/ghidra-mcp

⭐ 6,550 · Java · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/bethington/ghidra-mcp) · 个人维护

**为 AI 客户端接入 Ghidra 逆向工程的 MCP 服务器**

提供 MCP 协议桥接层：Ghidra 扩展在 Ghidra 内以 HTTP 提供服务，Python 桥接程序作为 MCP 服务器供 AI 客户端连接，暴露 227 个工具覆盖反编译、调用图、P-code 模拟、调试器集成、批量重命名/注释、脚本执行等。安装需 Ghidra 12.2、Java 25 与 uv；扩展与 Ghidra 版本严格绑定。提供发布版二进制、源码构建与 Docker 部署，无原生 MCP 服务器，须经桥接程序。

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

- 227 个 MCP 工具，含写操作（重命名、类型、注释、结构创建）
- GUI 插件与 headless 服务器两种模式，Docker 可用于 CI/CD
- P-code 模拟与 16 个 /debugger/* 调试器端点（GUI 模式）
- 约定强制层：Auto-fix/Warn/Reject 三级命名与类型规则

## 适用场景

- 让 Claude 等 MCP 客户端直接分析、反编译和注释二进制
- 批量文档化函数并在二进制版本间迁移文档
- 无 GUI 的自动化逆向分析流水线

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L25: A production-ready Model Context Protocol (MCP) server that bridges Ghidra's powerful reverse engineering capabilit
> L33: > **You need both.** The extension serves HTTP from inside Ghidra; the bridge is
> L92: - **Headless and GUI modes** — Run with or without the Ghidra GUI. Docker-ready for CI/CD pipelines and automated a

## 星数曲线

```mermaid
xychart-beta
    title "bethington/ghidra-mcp 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 6303 --> 6572
    line [6325, 6331, 6359, 6373, 6383, 6388, 6395, 6406, 6412, 6422, 6434, 6445, 6449, 6460, 6472, 6480, 6487, 6495, 6498, 6500, 6501, 6514, 6521, 6529, 6535, 6541, 6550]
```

2026-11-24 6,325 → 2026-12-23 6,550（+225）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `56f774e1cf92` · [字段定义](../../DATASET.md)*
