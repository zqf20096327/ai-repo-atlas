# mischief/clm

⭐ 14 · C · ISC · 推送 2026-12-26 · [GitHub](https://github.com/mischief/clm) · 个人维护

**C 语言可嵌入式 LLM agent，带 Lua 插件系统**

clm 是一个以 C 实现的 LLM agent 运行库与终端程序：提供 ncurses TUI、headless CLI 及 GTK4 窗口三种前端，内置 shell 执行、文件读写工具与 MCP 客户端；通过 Lua 5.4 插件系统（沙箱化、异步 HTTP）扩展自定义工具，支持 agent 人格配置、会话中热切换 provider/model、上下文自动压缩、工具级权限提示与令牌桶限速。传输层抽象为小型宿主接口，可移植核心仅依赖 cJSON，README 给出 ESP32-S3 嵌入示例；支持 OpenAI 兼容与 Anthropic 原生两种协议。构建需 meson 及一组系统库，面向 Linux/OpenBSD 等平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | ISC |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Lua 5.4 沙箱插件系统，支持异步 HTTP 与独立状态隔离
- MCP 客户端可接入 stdio/HTTP 外部工具服务器
- OpenAI 兼容与 Anthropic Messages 双协议，Anthropic 连接自动 prompt 缓存
- 可移植核心仅依赖 cJSON，提供 ESP32-S3 嵌入示例与 musl 静态构建

## 适用场景

- 在终端/GTK 窗口中运行可接多家后端的 agent 会话
- 用 Lua 插件为 agent 注册自定义工具
- 将 agent 核心嵌入 ESP32 等资源受限设备
- 通过 MCP 汇聚外部工具服务器的能力

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: An embeddable LLM agent in C with a Lua plugin system.
> L17: - Lua 5.4 plugin system for custom tools (sandboxed, async HTTP)
> L20: - MCP client: pull in tools from external

## 星数曲线

```mermaid
xychart-beta
    title "mischief/clm 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-28", "2026-12-30"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-01 13 → 2026-12-30 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `81b89978c102` · [字段定义](../../DATASET.md)*
