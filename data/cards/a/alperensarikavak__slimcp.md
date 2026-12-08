# alperensarikavak/slimcp

⭐ 3 · TypeScript · MIT · 推送 2026-11-27 · [GitHub](https://github.com/alperensarikavak/slimcp) · [官网](https://www.npmjs.com/package/slimcp) · 个人维护

**为 MCP 客户端裁剪工具 token 占用的审计与代理**

以单个 stdio MCP 服务器形式运行的代理：将客户端连接的多个 MCP 服务器收敛为一个入口，用 BM25 搜索（find_tools）按需返回压缩后的工具 schema，常驻固定三个元工具，并配合自动 pin、延迟启动、输出 token 上限与破坏性工具拦截。附带只读 audit 命令，扫描本机 MCP 配置、统计每客户端 token 占用并按 200K 窗口比例给出 A–F 分级；init/restore 命令带备份地改写或还原客户端配置文件。面向使用 Claude Desktop、Claude Code、Cursor、VS Code、Windsurf、Gemini CLI、Codex 等客户端的开发者。经 npm 分发，也提供 Docker 镜像与库 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- npx slimcp audit 只读审计各 MCP 客户端的 token 占用并给出 A–F 分级
- 以 BM25 搜索按需返回压缩工具 schema，常驻三个元工具
- 自动 pin 常用工具、服务器延迟启动、输出 token 上限
- init --yes 自动改写各客户端配置，带时间戳备份与 restore 还原

## 适用场景

- Claude Desktop 等客户端因连接多个 MCP 服务器导致上下文被工具定义占满
- 审计本机所有 MCP 配置的 token 开销并分级
- 自定义 agent 需要按需搜索工具而非预载全部 schema

## 场景标签

 · 领域:LLM 基础设施/开发者工具

## 证据(README 行号)

> L3: **Cut MCP tool token usage by 90%+ — an MCP proxy and context-window audit for Claude Desktop, Claude Code, Cursor, 
> L79: 1. Your client starts **one** server — slimcp — instead of many.
> L96: |`npx slimcp serve --config FILE`|The proxy itself, over stdio. This is what your client launches.|

## 星数曲线

```mermaid
xychart-beta
    title "alperensarikavak/slimcp 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0e32278e4457` · [字段定义](../../DATASET.md)*
