# gtanczyk/genaicode

⭐ 66 · TypeScript · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/gtanczyk/genaicode) · [官网](https://grzegorz.tanczyk.pl/genaicode/) · 个人维护

**统一运行多个编码 Agent 的桌面应用/CLI/TS 库**

GenAIcode 在用户已有的 Agent 登录（Claude Code、Codex、Antigravity、Copilot CLI、Gemini CLI 等）之上提供统一层：桌面端由一个 lead agent 拆分任务给多个 agent 并合并改动；CLI 通过 npx 运行，run --verify 可在测试失败时将结果回传 agent 重试；TypeScript API 为每个 agent 驱动提供统一的事件与结果接口，支持任务转向、审批、sandbox 策略、每任务 MCP 服务器。产品本身不选择模型、不加自己的 agent 循环，登录与计费留在用户各 agent 账户下。要求 Node.js 22.5+（桌面应用自带）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面端单窗口多 agent 协作：lead agent 拆分任务、逐一执行并合并
- run --verify 将失败的检查结果回传 agent 自动重试
- TypeScript API 为各 agent 驱动提供统一事件与结果接口
- 无遥测，使用用户已有的 agent 登录与计费

## 适用场景

- 在一个界面里同时指挥 Claude Code 与 Codex 等多个编码 agent
- 让 CI 式命令自动修复失败的测试
- 在自己的应用或 Vite 开发服务器中嵌入 agent 面板

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Run your coding agents together.
> L80: The agent keeps its own login, billing and sandbox; GenAIcode picks no model and adds no
> L81: agent loop of its own.

## 星数曲线

```mermaid
xychart-beta
    title "gtanczyk/genaicode 星数(近 5 点)"
    x-axis ["2026-10-27", "2026-11-06", "2026-11-08", "2026-11-26", "2026-11-29"]
    y-axis "stars" 46 --> 67
    line [52, 47, 65, 66, 66]
```

2026-10-27 52 → 2026-11-29 66（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `133d0c249a74` · [字段定义](../../DATASET.md)*
