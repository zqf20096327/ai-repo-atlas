# branespaceai/branespace

⭐ 71 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/branespaceai/branespace) · [官网](https://branespace.ai) · 组织维护

**面向个人与企业的模块化 AI 操作空间**

以模块化架构组织的开源 AI 操作空间：核心（Core）与 Web Shell 组成，代理、模型接入、记忆架构、工具、MCP、通道、第三方集成与完整应用均通过插件连接，内核提供权限作用域、显式审批与操作历史审计。存储默认捆绑 SQLite，可切换 PostgreSQL、Oracle、MySQL、SQL Server。支持本地模型与远程提供商组合使用。安装覆盖 macOS/Homebrew、Windows/Chocolatey、Linux APT/DNF，也可用 CPython 3.14 从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 组件级模块化：代理、模型提供商、工具、MCP、应用均以插件接入
- 权限作用域、显式审批与操作历史审计机制
- 存储后端可替换：SQLite 内置，可选四种企业数据库
- 插件 SDK（plugin.json 清单与 branespace.plugin_api 版本化契约）

## 适用场景

- 搭建个人 AI 助手工作区并自选模型提供商
- 企业环境中以权限与审计方式托管 AI 系统
- 在私有 LAN 上运行本地模型并组合远程服务
- 开发插件为系统添加模型、工具或工作区应用

## 场景标签

`AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Fully modular intelligence and an agentic AI system for personal and enterprise use.**
> L17: Branespace is an open-source, personal AI operating space built around modular intelligence.
> L21: From agents and harnesses to memory architectures, open or closed model providers, compute resources, tools, MCPs, 

## 星数曲线

```mermaid
xychart-beta
    title "branespaceai/branespace 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-29"]
    y-axis "stars" 7 --> 76
    line [12, 45, 47, 70, 71, 71]
```

2026-12-21 12 → 2026-12-29 71（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ca334a0b6b19` · [字段定义](../../DATASET.md)*
