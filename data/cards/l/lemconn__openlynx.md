# lemconn/openlynx

⭐ 200 · Rust · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/lemconn/openlynx) · 个人维护

**自托管 LLM/MCP 网关：让模型客户端接入任意上游提供商**

面向开发者的自托管网关，单个可执行文件在 127.0.0.1:19530 提供模型与 MCP 工具服务。内置 SQLite 控制台管理提供商、模型与客户端密钥，并展示模型请求日志；MCP 服务可通过 YAML 或本地 SQLite 管理 API 配置。支持临时/持久客户端密钥、内置 Anthropic/DeepSeek/Google/OpenAI/OpenRouter 提供商目录，采用 YAML 声明模型与上游端点。提供 macOS/Linux/Windows 独立二进制，也可用 Rust/Node.js/pnpm 源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单可执行文件自托管，内嵌 SQLite 管理控制台
- 协议转换：将 Claude Code/Codex/Gemini CLI 等客户端接入任意上游模型
- YAML 或 SQLite 管理 API 配置模型与 Streamable HTTP MCP 服务
- 内置 Anthropic、DeepSeek、Google、OpenAI、OpenRouter 提供商目录

## 适用场景

- 本地统一代理多个模型客户端与工具的请求
- 在无attended环境下用固定客户端密钥运行网关
- 通过浏览器控制台管理模型、密钥并查看请求日志

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: OpenLynx is a self-hosted LLM and MCP gateway for developers. One executable serves your model clients and tools on 
> L30: Start with `openlynx --config gateway.yaml`. Point an LLM client at `http://127.0.0.1:19530/v1` and select `my-chat

## 星数曲线

```mermaid
xychart-beta
    title "lemconn/openlynx 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 199 --> 201
    line [200, 200]
```

2026-12-09 200 → 2026-12-10 200（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `03d43834d375` · [字段定义](../../DATASET.md)*
