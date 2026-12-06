# mattiamalonni/chat-for-opencode

⭐ 11 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/mattiamalonni/chat-for-opencode) · [官网](https://marketplace.visualstudio.com/items?itemName=mattiamalonni.chat-for-opencode) · 个人维护

**VS Code 侧边栏聊天扩展：接入开源 OpenCode 编码 agent**

非官方 VS Code 扩展，把开源编码 agent OpenCode 嵌入侧边栏：OpenCode SDK 随扩展捆绑，无需另装 CLI 或服务器。支持连接任意模型提供商并从工具栏切换模型、agent（Build/Plan）与推理力度；每次编辑与 shell 命令需 Allow/Reject 确认，提供原生 diff 查看与整轮回滚；含子 agent 与后台任务管理、MCP 服务器连接、技能执行、上下文用量与成本统计。无遥测，API key 交由 OpenCode 保管；会话与 OpenCode CLI/TUI 共享。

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

- OpenCode SDK 2.4.3 随扩展捆绑，零配置安装
- 任意模型提供商接入，工具栏切换模型/agent/推理力度
- 每次编辑与 shell 命令 Allow/Reject，原生 diff 与回滚/分叉
- MCP 与技能执行、子 agent 与后台任务跟踪

## 适用场景

- 在 VS Code 里通过对话让 agent 修改代码并逐条审批编辑
- 用 Plan agent 拆解任务后一键交给 Build 执行
- 跟踪并干预子 agent 与后台 shell 任务
- 关注隐私的开发者使用无遥测的编码助手客户端

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **The open-source coding agent, right in your VS Code sidebar.**
> L23: ||**Install and chat. That's it.** OpenCode is bundled inside the extension: no CLI, no server, no ports, nothing e
> L36: 3. **Connect a provider** from the _OpenCode: Connect Provider…_ panel.

## 星数曲线

```mermaid
xychart-beta
    title "mattiamalonni/chat-for-opencode 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-03 10 → 2026-12-06 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `7c375588608e` · [字段定义](../../DATASET.md)*
