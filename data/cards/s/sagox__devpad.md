# sagox/devpad

⭐ 6 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/sagox/devpad) · [官网](https://sagox.github.io/devpad/) · 个人维护

**离线单二进制开发者工具箱：检测/解析 MCP、SSE、LLM token 等**

7.2 MB 的 Go 静态单二进制离线工具集，覆盖终端、本地 Web UI 与编码 agent 三种使用形态。从 stdin 读取剪贴板等输入后 5 ms 内自动识别 MCP JSON-RPC、OpenAI/Anthropic/Gemini SSE 流、JWT、X.509、cron、CIDR、JSON/YAML/TOML 等 22 个子命令对应的格式；可运行 loopback 绑定的 Cmd+K 本地工作台（19 个工具）与离线 MCP stdio 服务器。强调零外发：资源内嵌、严格 CSP、默认拒绝非回环绑定。限制包括启发式 token 估算（±10–15%）、不支持 PCRE 反向引用、cron 仅 5 字段、HTTP 载荷 10 MB 上限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- stdin 自动检测格式（<5 ms）+ 22 个 CLI 子命令，全程 --json 输出
- MCP JSON-RPC 2.0 帧解码与 OpenAI/Anthropic schema 校验工具
- 零外发架构：go:embed 内嵌资源、严格 CSP、默认仅回环绑定、POST 请求校验 per-process token
- 同一 Go 引擎驱动 CLI、本地 Web UI 与 Go-WASM 浏览器版

## 适用场景

- 调试本地 MCP/LLM 调用 trace 而不把敏感 token 发到第三方网站
- 给 Claude Code/Cursor 等编码 agent 挂载离线 MCP 检查工具
- 离线解码与验证 JWT、X.509 证书、cron 表达式
- 浏览器里 100% 客户端试用（Go-WASM demo）

## 场景标签

 · 领域:开发者工具/AI 协议调试

## 证据(README 行号)

> L10: **A 7.2 MB single-binary, zero-egress offline developer & AI-protocol workbench** for your terminal, browser, and c
> L84: ### 3. Offline MCP Server (`devpad mcp`) & Agent Skill
> L24: |**devpad**|**7.2 MB static Go binary** (2 direct deps, 0 transitive, `CGO_ENABLED=0`)|Auto-detecting + 22 subcomma

## 星数曲线

```mermaid
xychart-beta
    title "sagox/devpad 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-23 6 → 2026-12-26 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `61b278f118f6` · [字段定义](../../DATASET.md)*
