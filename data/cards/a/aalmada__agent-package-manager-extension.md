# aalmada/agent-package-manager-extension

⭐ 3 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/aalmada/agent-package-manager-extension) · [官网](https://antaoalmada.dev/agent-package-manager-extension/) · 个人维护

**独立开发的 VS Code 扩展：在编辑器内浏览管理 APM agent 包**

为开源命令行工具 Agent Package Manager（APM）提供的独立 VS Code 扩展，声明与 Microsoft 及 APM 项目无隶属关系。扩展提供 APM 视图、命令面板、上下文菜单、任务等入口，用于浏览与检索 marketplace 目录、预览安装变更、按版本安装/更新/卸载包到工作区或全局范围，编辑 apm.yml 与 lockfile，运行校验、编译与审计，导出 SBOM、管理可执行信任与 MCP 服务器。支持通过 GitHub 账号或 token 访问私有仓库。依赖 APM CLI（目标版本 0.39.2），不支持浏览器版编辑器与虚拟工作区。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在编辑器内浏览 marketplace 目录并预览安装变更后安装包
- 管理 apm.yml 与 lockfile，运行校验、编译与审计
- 配置 marketplace、连接私有仓库并管理 MCP 服务器
- 依赖检查、SBOM 导出与可执行信任管理

## 适用场景

- 团队共享同一套 AI 编码 agent 技能与指令包
- 在 VS Code 内统一管理 agent 包与 MCP 服务器
- 接入私有 marketplace 仓库安装受保护的包

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Agent Package Manager (APM) is the open-source command-line tool behind those installs. It manages skills, instructi
> L24: - **Manage sources and access:** configure user and project marketplaces, connect to private repositories, and mana

## 星数曲线

```mermaid
xychart-beta
    title "aalmada/agent-package-manager-extension 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `2a93a4ed6ca8` · [字段定义](../../DATASET.md)*
