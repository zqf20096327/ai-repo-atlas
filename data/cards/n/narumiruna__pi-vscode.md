# narumiruna/pi-vscode

⭐ 11 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/narumiruna/pi-vscode) · [官网](https://marketplace.visualstudio.com/items?itemName=narumi.narumi-pi) · 个人维护

**在 VS Code 中使用 Pi 编码代理的扩展**

将 Pi 编码代理接入 VS Code 的扩展：在侧边栏或编辑器会话中就代码提问，支持并发多个会话、附加代码上下文（可查看与脱敏）、以只读策略生成聚焦编辑提案并需显式 Apply 应用；同时提供 Git 变更审查、诊断修复、失败测试修复、调试上下文提问、Git worktree 管理等命令。捆绑 Pi 运行时，无需单独安装 Pi 或 Node.js；需 VS Code 1.146.0 以上及已配置的 Pi provider。普通 agent 会话可不经预览直接改文件。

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

- 聚焦编辑采用只读生成提案 + 显式 Preview/Apply 流程
- 支持并发侧边栏会话与编辑器会话（共享工作区文件与凭据，不隔离）
- 捆绑 Pi 运行时，无需单独安装 Pi 或 Node.js
- 提供 Git 审查、诊断/测试修复、调试上下文、worktree 等工作流命令

## 适用场景

- 在 VS Code 中附加代码片段向 AI 提问
- 生成代码修改提案并逐块预览后再应用
- 并发运行多个代理会话处理不同任务
- 让代理审查 Git 变更或修复失败的测试

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: Use your existing Pi providers, models, and tools in VS Code.
> L38: 2. A configured Pi provider for model requests.

## 星数曲线

```mermaid
xychart-beta
    title "narumiruna/pi-vscode 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-31 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5182a3dd031d` · [字段定义](../../DATASET.md)*
