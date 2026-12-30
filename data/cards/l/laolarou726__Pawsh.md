# laolarou726/Pawsh

⭐ 85 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/laolarou726/Pawsh) · [官网](https://pawsh.larou.io) · 个人维护 · 中文 README

**GPU 加速的跨平台终端与 SSH 客户端，含可选 AI 助手**

用 Rust 与 GPUI 0.3 构建的终端模拟器与 SSH 客户端，覆盖 macOS/Windows/Linux。核心为 GPU 加速渲染的终端，围绕 31 个可实时开关的内置插件扩展：SSH/SFTP/端口隧道、Docker/Podman/Kubernetes、Mosh、串口、tmux 连接管理，配合拆分面板、命令面板、IntelliSense 补全、会话录制、加密云同步与 WASM/Lua 插件。AI 助手默认关闭，需自带 API key 或本地 Ollama，且不会自动执行命令。通过 Homebrew/Winget/预构建安装包分发，也可 cargo 源码构建。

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

- GPU 加速渲染，支持字体连字、CJK/emoji 对齐与终端内图片
- 31 个内置插件可实时开关，支持第三方 WASM/Lua 插件
- 统一侧栏管理 SSH/SFTP/Mosh/容器/串口/tmux 连接，双向同步 ~/.ssh/config
- 凭据仅存于系统原生密钥链，可选加密云/团队同步

## 适用场景

- 远程服务器运维中统一管理 SSH 连接与文件传输
- 通过 Docker/K8s 插件查看容器内会话
- 在终端中使用拆分面板与命令块提升命令行工作效率
- 中英双语界面下定制主题与字体链

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L39: Press `Cmd+K` *(macOS)* or `Ctrl+Shift+K` *(Windows / Linux)* to jump anywhere instantly — connect to saved servers
> L73: All **31 built-in plugins** can be turned on or off live in **Preferences → Plugins** (the AI Assistant is **off by

## 星数曲线

```mermaid
xychart-beta
    title "laolarou726/Pawsh 星数(近 7 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 15 --> 91
    line [21, 41, 52, 61, 65, 70, 85]
```

2026-12-23 21 → 2026-12-30 85（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `3be1662587f2` · [字段定义](../../DATASET.md)*
