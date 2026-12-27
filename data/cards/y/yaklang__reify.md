# yaklang/reify

⭐ 4 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yaklang/reify) · [官网](https://reify.yaklang.com/) · 组织维护 · 中文 README

**面向 agent 的本地二进制与字节码逆向分析入口**

单二进制入口层，将原生二进制、固件、eBPF、WebAssembly、Java/JVM 归档与 .NET 程序集分派给上游后端解析，返回确定性 JSON 信封。提供 31 个 CLI 命令与 32 个 MCP 工具，二者共享同一信封与退出码，支持反汇编、LowIR/SSA 提升、伪 C 生成、结构体恢复、Java 反编译与字节级溯源。构建需 Go 1.25+、C 工具链与 PCRE2（cgo）；解析与反编译逻辑位于上游 yaklang/javajive 等后端。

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

- 31 个 CLI 命令与 32 个 MCP 工具共享同一 JSON 信封与退出码
- 24 种架构解析器与 10 种容器/固件加载器
- Java/JVM 归档解析反编译纯 Go 实现、零 JDK 依赖
- 每个结果字节可溯源，支持 SQLite 持久化项目存储

## 适用场景

- 让 MCP 客户端或 agent 以工具形式检查二进制文件
- 恢复 stripped 二进制的函数边界并读取伪 C 代码
- 批量分析 jar/apk/dex 与 .NET 程序集的类与方法

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L19: `reify` is the single-binary entry layer for agents and tools that inspect binaries. It dispatches
> L24: one deterministic JSON envelope (`schema_version: 1`) over the CLI, an MCP server, and an agent skill.

## 星数曲线

```mermaid
xychart-beta
    title "yaklang/reify 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2026-12-27 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `90f3f6622866` · [字段定义](../../DATASET.md)*
