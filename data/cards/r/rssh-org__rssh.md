# rssh-org/rssh

⭐ 544 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/rssh-org/rssh) · [官网](https://rssh.ofcoder.com/) · 组织维护 · 中文 README

**面向运维与开发者的多平台 SSH 终端客户端，内置读取终端的 AI 助手**

跨 macOS/Windows/Linux/Android/iOS/HarmonyOS 的 SSH/Telnet/串口终端工具，提供颜色标记命令块、Docker/K8s 容器动态发现、SFTP、端口转发、会话录制与跨端加密同步（密钥存本机钥匙串，配置同步至用户自己的 GitHub 仓库）。AI 部分以 triage 面板读取终端输入输出并提议命令，用户批准后执行；通过 MCP 使 Codex/Claude Code 等本地 agent 复用已连接终端。另有 JetBrains 插件版本与 rssh status CLI。服务器端无需安装组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI triage 读取终端输入/输出并提议命令，需用户批准后执行
- 通过 MCP 让 Codex/Claude Code 复用已连接的 RSSH 终端
- Docker/K8s 容器动态发现并打开临时 exec 终端
- 提供桌面、移动端、JetBrains 插件与 CLI，共享同一数据存储

## 适用场景

- 管理大量服务器与容器的 SSH 连接和文件传输
- 让 AI 帮忙排查远程登录失败等终端问题
- 手机/平板上通过虚拟按键条操作远程终端
- 在 JetBrains IDE 内嵌终端工具窗口统一管理连接

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: > RSSH goes further: commands become navigable blocks, containers are discovered live, and the AI reads the terminal
> L28: Not another chat box. Nothing to install on your servers — it works like a human operator, reading the terminal's i
> L59: - **SSH** -- password, private key, SSH agent/Pageant, keyboard-interactive, jump host (ProxyJump)

## 星数曲线

```mermaid
xychart-beta
    title "rssh-org/rssh 星数(近 13 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 531 --> 545
    line [532, 536, 535, 534, 535, 536, 537, 538, 539, 540, 542, 543, 544]
```

2026-11-21 532 → 2026-12-20 544（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4b2005d4841d` · [字段定义](../../DATASET.md)*
