# d3vmeh/dsh-fetch-timeouts

⭐ 17 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/d3vmeh/dsh-fetch-timeouts) · 个人维护

**DeepSeek Harness 插件：调高 Node HTTP 超时，本地慢模型不被 5 分钟掐断**

面向 DeepSeek Harness（dsh）的插件，进程级调高 Node fetch（undici）的 headers/body 两项 300 秒默认超时，默认提升到 30 分钟，可通过 cordis.patch.yml 配置。插件本身不修改用户文件，并在 stderr 打印各 llm-pi-ai 路由仍存在的 dsh 内置 5 分钟 streamIdleTimeoutMs 限制及对应的一行修复配置。需 Node 22.19+，支持 desktop/web/headless 多 profile 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 进程级调高 Node fetch 的 headersTimeoutMs/bodyTimeoutMs，默认 30 分钟
- 打印仍受 dsh streamIdleTimeoutMs 限制的路由及对应配置行
- 保留已有 dispatcher 路由，兼容 dsh 的 HTTP_PROXY 代理设置
- 支持 desktop 插件页或 dsh plugin 命令安装，配置文件可调超时

## 适用场景

- 用 Ollama 或 LM Studio 本地跑模型时避免 5 分钟超时中断
- 模型生成大段工具调用（如整文件写入）时保持长连接
- 排查 dsh 中不同来源的超时报错并按类型修复

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Raises Node's HTTP timeouts for the whole DeepSeek Harness process, so a slow local model is not cut off after 5 min
> L42: Node's built-in `fetch`, which dsh's model adapters use, gives up when a server sends no response headers for 300 s

## 星数曲线

```mermaid
xychart-beta
    title "d3vmeh/dsh-fetch-timeouts 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-10", "2026-12-16", "2026-12-25", "2026-12-29"]
    y-axis "stars" 11 --> 18
    line [12, 13, 14, 16, 17, 17]
```

2026-11-30 12 → 2026-12-29 17（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e58fb8741aa2` · [字段定义](../../DATASET.md)*
