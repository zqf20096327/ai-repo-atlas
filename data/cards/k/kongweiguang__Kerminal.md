# kongweiguang/Kerminal

⭐ 35 · Rust · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/kongweiguang/Kerminal) · 个人维护 · 中文 README

**Rust+GPUI 原生桌面终端与远程运维工作台，内置 AI Agent**

用 Rust、GPUI 与 GPUI Kit 构建的原生桌面工作台：在本机、SSH、SFTP、嵌入式 RDP、Telnet 与串口会话中提供分屏、标签组与多窗口操作，并集成文件传输、容器（Docker/Podman/Compose）、tmux、端口转发与服务器监控等运维工具。AI 相关机制包括内置 Agent 侧栏（启动 Codex、Claude Code、PI Agent 等 CLI）、stdio/HTTP 双模 MCP 服务供外部 AI 客户端调用运行态工具族，以及零 WebView 的纯 GPUI 插件系统。提供 Windows/Linux/macOS 安装包，macOS 包未签名公证，需手动清除隔离属性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多协议会话：本机 Shell、SSH、SFTP、嵌入式原生 RDP（IronRDP）、Telnet、串口
- 双模 MCP：无窗口 stdio（kerminal-mcp）与本地 Streamable HTTP 服务
- 零 WebView 纯 GPUI 插件系统，Sidecar/Oneshot 子进程隔离运行
- 六区自定义工具栏、TOML 配置与 XChaCha20-Poly1305 加密凭据 Vault

## 适用场景

- 在单一桌面应用中并行管理本机与多台远程服务器的终端会话
- 通过 SSH 管理服务器容器、tmux 会话与端口转发
- 让外部 AI 客户端经 MCP 调用终端、SFTP 与容器操作工具
- 用 Rust SDK 开发原生插件扩展连接类型与 MCP 工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: Kerminal 是用 Rust、GPUI 和 GPUI Kit 构建的原生桌面工作台。你可以在彩色标签组、多级分屏与多窗口中并行操作本机、SSH、SFTP、嵌入式 RDP、Telnet 与串口会话；从自定义工具栏随时唤出文件传输
> L73: ## AI Agent 与双模 MCP
> L45: 4. **启用 AI 与扩展。** 在右侧 Agent 面板直接启动 Codex / Claude Code / PI Agent；在「设置 → MCP」复制无窗口 `kerminal-mcp` 配置给外部 AI 宿主，或在「设置

## 星数曲线

```mermaid
xychart-beta
    title "kongweiguang/Kerminal 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-12-04", "2026-12-08"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-08 34 → 2026-12-08 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a972f93f8c64` · [字段定义](../../DATASET.md)*
