# ziuus/goroute

⭐ 12 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ziuus/goroute) · [官网](https://goroute-website.vercel.app/) · 个人维护

**面向编码 Agent 的单二进制 LLM 网关与多账号路由器**

以 Go 单二进制（内嵌 Rust SIMD 加速与 Web 面板）形式运行的 LLM 网关，部署在开发者工具、编码 Agent 与上游模型之间；聚合多家平台的多账号连接，做轮询与优先级故障转移、协议转换（OpenAI/Anthropic/Gemini 格式互桥），并提供递归级联组合（combos）配置。通过 Web 面板或 CLI 管理服务商，支持一条命令为多个开发工具生成配置。无需 Docker/Python/Node.js，默认监听 8128 端口；性能数据为 README 自述基准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制运行，无 Docker/Python/Node.js 外部依赖
- OpenAI/Anthropic/Gemini 协议透明互转（/v1/chat/completions、/v1/messages）
- 多账号 OAuth 池化轮询与自动故障转移级联
- 一条命令为 Claude Code、Cursor、Codex、OpenCode 等 35 个工具自动生成配置

## 适用场景

- 让多个编码 Agent 共享一组上游模型账号并自动切换故障
- 在配置文件里定义主备级联，遇限流自动切到备用服务
- 用本地面板统一管理数十家服务商的 API key 与优先级

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L36: GoRoute is a single-binary LLM gateway engineered to sit between your developer tools, coding agents, and upstream 
> L44: - **Universal Protocol Translation**: Transparently bridges OpenAI Chat Completions, Anthropic Messages (`/v1/messa

## 星数曲线

```mermaid
xychart-beta
    title "ziuus/goroute 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-30", "2026-12-10", "2026-12-25", "2026-12-27", "2026-12-29"]
    y-axis "stars" 7 --> 13
    line [8, 9, 10, 11, 12, 12]
```

2026-11-23 8 → 2026-12-29 12（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `05ce886c8cc1` · [字段定义](../../DATASET.md)*
