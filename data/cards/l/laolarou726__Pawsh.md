# laolarou726/Pawsh

⭐ 98 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/laolarou726/Pawsh) · [官网](https://pawsh.larou.io) · 个人维护

**跨平台 GPU 加速终端与多协议远程工作台**

基于 Rust + GPUI 的 GPU 加速终端与远程工作台，支持 macOS/Windows/Linux。核心终端含两层 GPU 文字渲染、shell 集成、命令历史与智能补全；以 36 个可热开关的模块化插件扩展 SSH、SFTP、RDP/VNC、Docker/Kubernetes、Mosh、串口、tmux 等连接方式。宣称 100% 纯 Rust 供应链，无 OpenSSL/libssh2 依赖。附带默认关闭的 BYOK AI 助手，支持 OpenAI/Anthropic/Gemini/Ollama 等流式对话与 MCP 客户端；安全机制含危险命令防护、OS 钥匙链凭据存储与工作区信任校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 36 个无需重启即可开关的模块化插件，可退化为纯核心终端
- SSH/SFTP/RDP/VNC/Docker/K8s/Mosh/tmux 多协议统一侧边栏管理
- 可选 BYOK AI 助手：多提供商流式对话、Agent 模式、MCP 客户端
- 纯 Rust 供应链，零 OpenSSL/libssh2/CMake 依赖

## 适用场景

- 用一个工具管理 SSH 主机、容器与远程桌面会话
- 在终端中调用 AI 助手分析命令输出
- 从 Termius/PuTTY 等工具导入既有主机配置
- 团队通过云同步 Vault 共享连接配置

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L21: Most terminals make you choose between a bare-bones window and a heavy, cluttered app. **Pawsh** gives you a crisp,
> L46: - **Optional BYOK AI Assistant 2.0 (`pawsh.ai`, off by default)** — Real-time pure-Rust SSE/NDJSON streaming across

## 星数曲线

```mermaid
xychart-beta
    title "laolarou726/Pawsh 星数(近 10 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 98
    line [21, 41, 52, 61, 65, 70, 85, 90, 91, 91]
```

2026-12-23 21 → 2027-01-02 91（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ac064ea2b99b` · [字段定义](../../DATASET.md)*
