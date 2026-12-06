# directionally-local/autopilot

⭐ 222 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/directionally-local/autopilot) · [官网](https://directionallylocal.com/autopilot) · 组织维护

**开源终端编码 agent 与 SDK，支持自带 key 接入 25+ 提供商或本地模型**

TypeScript 编写的终端编码 agent，以 npm 包、Homebrew formula 和 npx 免安装方式分发，也可通过 dl 安装器运行。首次运行时选择免费层（GitHub 登录）、自带 API key 或自有 GPU（vLLM）路径；自带 key 时模型调用直连所选提供商。功能包括 plan/edit/auto 三种权限模式、不可逆操作守卫与 /undo、来自其他编码 agent 的配置导入（CLAUDE.md、Cursor rules 等）、子 agent 委派、无头 SDK（JSONL-over-stdio RPC）、SQLite+嵌入的跨会话记忆、LSP 与 MCP 扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OpenRouter、OpenAI、DeepSeek、Ollama 等 25+ 提供商或本地 vLLM 后端
- plan/edit/auto 模式与凭据文件读取、内网地址访问的防护机制
- 从 Claude Code、Cursor、Copilot 等工具导入现有配置
- 无头 SDK 提供 createAgentSession API 与 JSONL RPC 模式

## 适用场景

- 在终端里用自选模型进行代码编写与修改
- 在自有 GPU 上运行私有模型并接入编码 agent
- 团队共享本地模型，通过浏览器或终端使用
- 长时间无人值守的后台编码任务，带预算与检查点恢复

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13:  The open-source coding agent inside dl. It doesn't ask permission.
> L30: On the free tier, model calls go through Directionally Local's free tier service to its model host; it keeps usage 

## 星数曲线

```mermaid
xychart-beta
    title "directionally-local/autopilot 星数(近 12 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-12-06"]
    y-axis "stars" 173 --> 226
    line [177, 194, 216, 217, 218, 220, 221, 220, 221, 220, 222, 222]
```

2026-11-01 177 → 2026-12-06 222（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `26cf16183b55` · [字段定义](../../DATASET.md)*
