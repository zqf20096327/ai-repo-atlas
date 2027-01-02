# klarlabs-studio/scout

⭐ 14 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/klarlabs-studio/scout) · [官网](https://klarlabs-studio.github.io/scout/) · 组织维护

**单二进制浏览器自动化引擎，为 Go 应用与 AI agent 提供 MCP 工具**

以单个静态链接 Go 二进制提供四种访问点：CLI、内置 MCP 服务器、对话式聊天 UI 与 Go 库（支持 Gin 风格中间件组合）。核心浏览器动作不依赖推理提供商；本地运行需已安装 Chrome 或 Chromium，也可通过 SCOUT_REMOTE_CDP 附加到外部管理浏览器，官方发布基于 headless-shell 的容器镜像。特色机制包括动作验证回执、确定性 playbook 录制重放、持久任务存储与进程中断后的恢复工作流，以及可裁剪工具目录的 MCP profile（core/read/interact/diagnose/admin）。仓库自述该恢复工作流仍属待验证的产品假设。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制提供 CLI、MCP 服务器、聊天 UI 与 Go 库四种接口
- MCP 服务器使 Claude Desktop、Cursor、Cline 等 MCP 客户端获得浏览器工具，支持 profile 与 --curated 裁剪工具目录
- 动作验证回执与 --expected-* 后置条件校验，失败时退出非零并输出 JSON 错误信封
- 持久任务存储与会话句柄（persist/resume），用于进程中断后的对账恢复

## 适用场景

- 为 MCP 客户端（如 Claude Code、Cursor）接入浏览器自动化工具
- 在 Go 服务或 CI 中以确定性 playbook 录制并重放浏览器操作
- 从 shell 执行单次页面快照、抓取、截图与表单提交并校验结果

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L14: A single statically-linked `scout` binary gives you a CLI, an MCP server with browser automation tools (so any MCP-
> L24: Scout is a Go browser execution engine with a built-in MCP server. Its CLI and MCP server use the same Go engine, a
> L125: # MCP Server — give AI agents browser superpowers

## 星数曲线

```mermaid
xychart-beta
    title "klarlabs-studio/scout 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-04 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `54300e703d3a` · [字段定义](../../DATASET.md)*
