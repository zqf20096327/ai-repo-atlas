# mochow13/keen-code

⭐ 95 · Go · MIT · 推送 2026-11-28 · [GitHub](https://github.com/mochow13/keen-code) · [官网](https://mochow13.github.io/keen-code/) · 个人维护

**终端里的多模型 CLI 编码 Agent：读写文件与执行命令完成开发任务**

Go 编写的终端 AI 编码 agent，开发者在其仓库目录中以对话方式让模型读取/编辑文件、运行 shell 命令、搜索代码。提供 12 个内置工具、hashline 锚点原子编辑、MCP 外部工具接入、技能系统、最多 10 个并行子代理、持久记忆、上下文压缩与权限守卫。上下文默认采用跨回合 TurnMemory 摘要而非完整工具输出，可用 /tool-history full 切换。通过安装脚本或 npm 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 provider 支持，/model 切换（Anthropic/OpenAI/Gemini/DeepSeek/Kimi/GLM 等 11 家）
- hashline 锚点编辑：N:HASH 行锚校验，多操作原子应用，过期锚点拒绝
- 子代理并行委派（最多 10 个任务）与对抗性第二模型审查 /adversary
- MCP 服务器接入并自动生成技能，按需加载工具 schema

## 适用场景

- 在终端中让 AI 读取项目代码并直接修改文件、跑命令
- 接入自有 MCP 工具服务器扩展 agent 能力
- 为复杂任务配置专属子代理（独立模型与权限）
- 用 headless 模式在脚本中运行单轮编码任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: **Keen Code** is a terminal-based AI coding agent like Claude Code or Codex CLI. Written in Go, it is simpler, ligh
> L26: - **Multi-provider** — Anthropic, OpenAI, Codex (via OAuth), Gemini, DeepSeek, Kimi, GLM, MiniMax, OpenCode Go, Yol
> L40: - **Headless mode** — Run a non-interactive turn with `keen run "<prompt>"`, with `--format json` output, provider/

## 星数曲线

```mermaid
xychart-beta
    title "mochow13/keen-code 星数(近 13 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-01"]
    y-axis "stars" 72 --> 97
    line [74, 75, 76, 84, 85, 74, 90, 91, 92, 93, 94, 95, 95]
```

2026-10-29 74 → 2026-12-01 95（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `556f81455c20` · [字段定义](../../DATASET.md)*
