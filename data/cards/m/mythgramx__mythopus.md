# mythgramx/mythopus

⭐ 4 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/mythgramx/mythopus) · [官网](https://mythgramx.github.io/mythopus/) · 个人维护

**本机运行的通用 AI 代理：读写文件、执行命令、完成任意任务**

在本机运行的自组织通用 AI 代理，通过原生模型 tool calling 提供文件写入/读取、代码编辑、grep、补丁应用、shell 命令、图像与二维码读取、OCR 等工具；会话为后端拥有的后台任务，关闭标签页后继续运行，UI 通过 SSE/WebSocket 流式重放事件。支持技能文件、持久记忆（MEMORY.md 等）、知识库条目、多代理团队与 CEO 分层、定时自动化与 webhook、提供商重试与 failover 链。要求 Node.js ≥ 22.5 与 OpenAI 兼容端点；无沙箱，文件与 shell 工具直接操作本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仅用原生模型 tool calling，工具以 Zod schema 转为函数定义
- 37 个内置 OpenAI 兼容提供商，支持本地 Ollama / LM Studio
- 多代理团队与 CEO 分层委派，成员并行工作且各自保留上下文
- 守护进程模式：supervisor + systemd/launchd/Task Scheduler 开机自启

## 适用场景

- 让代理在本机读写文件、编辑代码并执行 shell 任务
- 搭建多代理团队并行拆解复杂请求
- 定时或通过 webhook 触发提示词自动运行
- 接入 Claude Code 等其他 ACP 代理并委派任务

## 场景标签

`AI 助手` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: An autonomous, general-purpose AI agent that runs on your own computer. Mythopus writes files, reads
> L5: extracts text from images — through **native model tool calling**, with a

## 星数曲线

```mermaid
xychart-beta
    title "mythgramx/mythopus 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `76a825f6458e` · [字段定义](../../DATASET.md)*
