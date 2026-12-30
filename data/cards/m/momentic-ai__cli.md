# momentic-ai/cli

⭐ 15 · 推送 2026-12-26 · [GitHub](https://github.com/momentic-ai/cli) · [官网](https://momentic.ai/docs) · 组织维护

**Momentic 官方 CLI：自然语言构建与运行端到端测试**

Momentic 官方命令行工具，用于通过自然语言提示构建、运行和管理 Web 与移动端到端测试。提供 skills 命令为编码 agent 安装 momentic-test、momentic-maintain、momentic-spec 三类技能文件，重跑可刷新技能与指令指针；提供 install-mcp 命令向本地客户端注册本地 momentic 与托管 momentic-hosted MCP 服务。入门走工作区向导并通过浏览器登录，无需创建 API key；要求 Node.js 22.x/24+，支持 Windows、macOS 与 Debian/Ubuntu（x86-64 与 arm64）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过自然语言提示构建、运行、管理端到端测试
- skills 命令向编码 agent 安装 momentic-test/maintain/spec 技能，可刷新更新
- install-mcp 注册本地与托管 MCP 服务
- 提供配套的 momentic-mobile CLI，两个 CLI 需同步升级

## 适用场景

- 为 Web 与移动应用编写和维护端到端测试
- 在 Claude Code 等编码 agent 中集成测试技能
- 注册本地或托管的 MCP 服务接入测试工作流

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: The official CLI for Momentic. It allows you to build, run, and manage your
> L10: Using a coding agent? `npx momentic skills --target claude-code` installs
> L20: Run `npx momentic install-mcp --client claude-code` to register local `momentic`

## 星数曲线

```mermaid
xychart-beta
    title "momentic-ai/cli 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-10", "2026-12-30"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-01 14 → 2026-12-30 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7a70780d4538` · [字段定义](../../DATASET.md)*
