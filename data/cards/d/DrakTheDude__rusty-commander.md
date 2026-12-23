# DrakTheDude/rusty-commander

⭐ 3 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/DrakTheDude/rusty-commander) · [官网](https://github.com/DrakTheDude/drax-commander-releases/releases/latest) · 个人维护

**面向 Linux/macOS 用户的 Rust 双面板终端工作区，带本地 LLM Agent**

以 Norton Commander 传统为蓝本的 TUI 工作区，单一静态 Rust 二进制提供 12 个面板：文件/压缩包、持久后台任务、systemd 服务、Docker、Kubernetes、网络与 SSH、进程、AMD/NVIDIA GPU 遥测等。内嵌本地 LLM Agent（Rusty）通过 OpenAI 兼容 /v1 接口连接本地推理服务，35 个工具在 Rust 侧解析校验，15 个变更类工具需人工审批门控，敏感路径与关键目标 fail-closed 硬拒绝，操作日志写入 0600 权限 JSONL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一静态二进制，无 Tokio/OpenSSL 依赖，APT/.deb、musl 二进制、AUR、cargo install 多渠道分发
- 本地 LLM Agent：35 个 Rust 侧强制工具 + MCP 客户端与只读 --mcp-server，60 秒审批弹窗
- 12 面板覆盖文件、Docker、Kubernetes、GPU/系统遥测与网络诊断
- 持久后台任务经 setsid 分离，在终端关闭/SSH 断开后继续运行

## 适用场景

- 在终端里用键盘/鼠标一站式管理文件、容器、K8s 与服务
- 通过本地 LLM Agent 用自然语言执行带审批的文件与系统操作
- 实时查看 NVIDIA/AMD GPU、CPU、内存与网络遥测
- 长时间后台任务在 SSH 断开后继续运行并查看进度

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L8: A fast, security-hardened two-panel terminal workspace for **Linux and macOS** in the Norton Commander tradition — b
> L10: Manage **files & archives, durable background jobs, systemd services, Docker containers/images/volumes, Kubernetes 
> L20: - **Local-first & HTTPS-capable AI Agent (`Rusty`):** Talks directly to local `http://` or TLS-secured `https://` O

## 星数曲线

```mermaid
xychart-beta
    title "DrakTheDude/rusty-commander 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `abbced8d4f7f` · [字段定义](../../DATASET.md)*
