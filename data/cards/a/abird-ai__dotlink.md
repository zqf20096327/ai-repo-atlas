# abird-ai/dotlink

⭐ 16 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/abird-ai/dotlink) · 组织维护

**让 ChatGPT Web 通过 MCP 安全访问本地文件与工具的隧道服务器**

单一二进制实现 MCP 服务器、OpenAI 隧道传输、权限引擎、profile 管理与活动日志；在 ChatGPT 中 @dotlink 即可读写文件、运行 Git、构建测试、执行脚本，仅暴露显式授权的工具。启动目录默认只读，写/Shell/网络为独立授权，Linux 下 Shell 经 Bubblewrap 沙箱。支持 ChatGPT 官方 OpenAI Secure MCP Tunnel（出站连接，无公网入站端口），并兼容 Claude.ai（经 ngrok+OAuth）及其他 MCP Streamable HTTP 客户端与本地 stdio/loopback HTTP 客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制集成 MCP 服务器、OpenAI 隧道、权限引擎、profile 与活动日志
- 本地权限策略：启动目录默认只读，写/Shell/网络按需授予，Linux 默认 Bubblewrap 沙箱
- 多传输：OpenAI Secure MCP Tunnel、ngrok+OAuth、stdio、本地 Streamable HTTP
- 细粒度 profile 管理（allow/deny 路径、能力开关）与工具活动日志

## 适用场景

- 在 ChatGPT 网页端直接分析本地文件、生成报告或幻灯片
- 不用装 ChatGPT 桌面版或 SSH，让 ChatGPT 访问多台机器上的项目
- 为 Claude.ai 等远程 MCP 客户端提供带 OAuth 的本地工具接入
- 作为本地沙箱 MCP 服务器供本地客户端通过 stdio/HTTP 调用

## 场景标签

 · 领域:开发者工具/MCP 基础设施

## 证据(README 行号)

> L5: A single lightweight binary with an MCP server, OpenAI tunnel transport, permission engine, profiles, activity loggi
> L14: For ChatGPT, dotlink opens an outbound **OpenAI Secure MCP Tunnel directly from your machine to OpenAI**. Your MCP 
> L16: **Supports Claude.ai and other remote MCP clients** over HTTP/ngrok, plus local MCP clients over stdio or loopback 

## 星数曲线

```mermaid
xychart-beta
    title "abird-ai/dotlink 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 17
    line [11, 12, 13, 14, 15, 16, 16]
```

2026-12-03 11 → 2027-01-02 16（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `950ee2bcc447` · [字段定义](../../DATASET.md)*
