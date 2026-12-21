# abird-ai/dotlink

⭐ 14 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/abird-ai/dotlink) · 组织维护

**让 ChatGPT 网页版通过 MCP 安全操作本地文件与工具的单二进制程序**

以单个轻量二进制提供 MCP 服务器、OpenAI 隧道传输、权限引擎、profile 管理与活动日志。通过出站的 OpenAI Secure MCP Tunnel 让 ChatGPT Web/dot 在无公网入站端口、无第三方中继的情况下读取/编辑文件、运行 Git、执行脚本，仅暴露用户显式授权的工具。目录默认只读，写、shell、网络为独立授权；Linux 上 shell 默认经 Bubblewrap 沙箱。另支持 Claude.ai 及其他远程 MCP 客户端经 HTTP/ngrok+OAuth 接入，本地客户端可走 stdio 或回环 HTTP。安装提供 Linux/macOS/Windows 安装脚本，也可 Nix/Cargo 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制内置 MCP 服务器与 OpenAI 出站隧道，无公网入站端口
- 本地权限引擎：目录默认只读，写/shell/网络分项授权，Linux 默认 Bubblewrap 沙箱
- 支持 ChatGPT Tunnel、Claude.ai（ngrok+OAuth）、stdio 与本地 HTTP 多种传输
- profile 命令行管理多机器/多项目的授权配置

## 适用场景

- 在 ChatGPT 网页对话中直接分析本机文件并生成报告
- 不装桌面应用、不配 SSH，让 ChatGPT 访问多台机器上的项目
- 将本地项目以受限工具集接入 Claude.ai 或其他 MCP 客户端

## 场景标签

 · 领域:LLM 基础设施/MCP 接入

## 证据(README 行号)

> L5: A single lightweight binary with an MCP server, OpenAI tunnel transport, permission engine, profiles, activity loggi
> L7: - **Let your ChatGPT Web and your dot work directly on your computer through controlled, fine-grained access**: read
> L14: For ChatGPT, dotlink opens an outbound **OpenAI Secure MCP Tunnel directly from your machine to OpenAI**. Your MCP 
> L16: **Supports Claude.ai and other remote MCP clients** over HTTP/ngrok, plus local MCP clients over stdio or loopback 

## 星数曲线

```mermaid
xychart-beta
    title "abird-ai/dotlink 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-29", "2026-12-02", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 5 --> 15
    line [6, 7, 10, 11, 12, 13, 14, 14]
```

2026-11-07 6 → 2026-12-21 14（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9d214cc4aeab` · [字段定义](../../DATASET.md)*
