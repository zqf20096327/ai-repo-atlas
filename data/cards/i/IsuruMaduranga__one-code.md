# IsuruMaduranga/one-code

⭐ 88 · TypeScript · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/IsuruMaduranga/one-code) · 个人维护

**开源 CLI 编码代理：用任意模型/供应商重现 Claude Code 工作流**

基于 pi 构建的独立开源终端编码代理，将 Claude Code 的工作流（子代理、Git worktrees、auto mode、plan mode、权限管理、上下文管理）实现于开放的 harness 中，模型槽位可自由替换。直接读取现有 CLAUDE.md、.claude/ 配置、技能、命令、代理定义与 MCP 服务器配置，无需导入步骤；每个代理可分配不同模型与供应商，会话中可切换模型。依赖 Node.js 22.19+，MIT 许可；依赖 Claude Code 托管或桌面服务的功能不在范围内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 主代理与每个子代理可各自指定模型与供应商，会话中可切换模型
- 直接读取 CLAUDE.md、.claude/ 技能/命令/代理/权限规则与 MCP 配置
- 四档模型能力分层调整提示与工具指引，适配小模型/本地模型
- 自建两阶段分类器使 auto mode 在任意供应商上可用，支持命令沙箱

## 适用场景

- 已使用 Claude Code，希望换用其他模型并保留现有配置与工作流
- 同一会话中主任务用前沿模型、探索与测试用更便宜的模型
- 在本地或自定义供应商端点上运行终端编码代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: One Code rebuilds the Claude Code workflow around the model you choose.
> L18: One Code is an independent, open-source implementation built on
> L37: npm install -g @one-ai/one-code

## 星数曲线

```mermaid
xychart-beta
    title "IsuruMaduranga/one-code 星数(近 13 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-07", "2026-12-08"]
    y-axis "stars" 47 --> 91
    line [50, 51, 52, 53, 66, 79, 80, 81, 84, 86, 87, 88, 88]
```

2026-11-08 50 → 2026-12-08 88（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `fa076ad3df6e` · [字段定义](../../DATASET.md)*
