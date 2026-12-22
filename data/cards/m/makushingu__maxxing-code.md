# makushingu/maxxing-code

⭐ 7 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/makushingu/maxxing-code) · [官网](https://maxxing-code.com) · 组织维护

**终端里的开源编码 Agent：接任意 API key 辅助写代码**

以单一二进制分发的终端编码 Agent：用户给出自然语言任务，Agent 调用所选模型生成回答并可执行 shell 命令、修改文件。每次会话可选模型，价格与上下文长度来自内置目录；默认改动前询问，提供 default/accept-edits/plan/bypass 四种权限模式与跨模式生效的 allow/deny 规则。读取 MAXXING.md，并兼容读取 CLAUDE.md 与 AGENTS.md，支持 .mcp.json 接入 MCP 服务器。核心控制在 3000 行以内，无遥测、不静默更新。支持 Linux/macOS（Windows 需 WSL），尚未提供 npm 包与订阅登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一二进制、无需安装运行时，按会话选择模型，费用精确可知
- 四种权限模式与全局 allow/deny 规则，改动/执行前默认询问
- JSON 文件加任意语言脚本即可新增工具；skills/命令/子代理用 Markdown 添加
- 四种使用方式：交互终端、-p 脚本、--json 事件流、ACP 接入编辑器

## 适用场景

- 在终端里让 Agent 定位并修复失败的测试
- 脚本/流水线中以 -p 与 --json 批量调用代码审查
- 通过 ACP 把编码 Agent 接入自己的编辑器或工具
- 用本地 Ollama/vLLM 端点离线运行编码助手

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L10: An open source coding agent for your terminal, small enough to read and easy to make your own. It works with
> L29: - **Four ways to use it.** Interactive terminal, `-p` for scripts, `--json` for an event stream, and `acp` to plug
> L32: - **A small core.** The agent loop, sessions, compaction and permissions fit in under 3,000 lines you can read.

## 星数曲线

```mermaid
xychart-beta
    title "makushingu/maxxing-code 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-20", "2026-12-22"]
    y-axis "stars" 3 --> 8
    line [4, 6, 7, 7]
```

2026-12-14 4 → 2026-12-22 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `90e75f00f23c` · [字段定义](../../DATASET.md)*
