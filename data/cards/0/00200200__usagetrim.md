# 00200200/usagetrim

⭐ 43 · Python · MIT · 推送 2026-11-14 · [GitHub](https://github.com/00200200/usagetrim) · [官网](https://00200200.github.io/usagetrim/) · 个人维护

**压缩测试与构建输出的本地 CLI 与 MCP 服务器**

面向 AI 编码工作流的本地工具：通过格式专用过滤器压缩 pytest、Docker、cargo、go、kubectl、terraform 等测试与构建输出，保留失败细节，其余内容存入本地缓存并脱敏密钥，可按引用恢复。以 CLI 和 MCP 服务器两种形态提供，支持 stdio 与遗留 HTTP+SSE 传输，提供 Claude Code、Claude Desktop、Codex、Cursor、Windsurf 的安装路径与工具配置 profile（minimal/coding/desktop/full）。Token 计数为本地估算，demo 模式无模型调用。需 Python 3.11+ 与 uv。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 针对 pytest/Docker/cargo/go/kubectl/terraform 等格式的专用过滤器
- 输出存入本地缓存，密钥脱敏后可按引用恢复
- MCP 服务器支持 stdio 与 HTTP+SSE 传输及 4 种工具 profile
- usagetrim gain 提供按工具族的本地 token 节省统计

## 适用场景

- 给 Claude Code 等 agent 喂更短的测试与构建日志
- 长 CI 输出只保留失败上下文、其余按需检索
- 压缩第三方 MCP 服务器返回的大段 JSON 结果

## 场景标签

 · 领域:开发者工具/LLM上下文管理

## 证据(README 行号)

> L3: A local CLI and MCP server for compacting verbose test and build output.
> L6: Integrations are available for Claude Code, Codex, Cursor,
> L76: - **Focused helper agents.** The plugin adds `scout` (read-only search) and `runner` (tests and builds, failures on

## 星数曲线

```mermaid
xychart-beta
    title "00200200/usagetrim 星数(近 2 点)"
    x-axis ["2026-10-29", "2026-12-01"]
    y-axis "stars" 42 --> 44
    line [43, 43]
```

2026-10-29 43 → 2026-12-01 43（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `4c40b3c688dc` · [字段定义](../../DATASET.md)*
