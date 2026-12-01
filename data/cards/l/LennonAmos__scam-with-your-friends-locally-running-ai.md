# LennonAmos/scam-with-your-friends-locally-running-ai

⭐ 3 · C# · MIT · 推送 2026-11-02 · [GitHub](https://github.com/LennonAmos/scam-with-your-friends-locally-running-ai) · 个人维护

**为游戏 Scam With Your Friends 接入本地 Ollama AI 的 Mod**

一个 Unity 游戏 Mod，将 Scam With Your Friends 的游戏内聊天 AI 替换为本机或 Tailscale 远程主机上的 Ollama 服务，支持在游戏设置中选择已安装模型、刷新模型列表并测试本地 AI，含上下文与输出 token 起始参数。适配游戏 0.1.95-swyf（Steam build 26261495）。提供 Windows setup.exe 与 Linux（面向 Proton 下的 Windows 版游戏）easy 安装脚本，脚本自动补齐依赖、校验 SHA-256 并支持 --check/--uninstall/--game-path。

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

- 游戏内选择 Ollama 模型并调整设置、测试本地 AI
- 支持本机或 Tailscale tailnet 内远程 Ollama 服务器
- Linux easy 安装脚本覆盖 Arch/Debian/Fedora 并校验 SHA-256
- 针对特定游戏版本（0.1.95-swyf）做 DLL 哈希校验与还原

## 适用场景

- 和好友联机时让游戏聊天 AI 由本机 Ollama 模型驱动
- 通过 Tailscale 把家里 GPU 机器上的 Ollama 共享给游戏机使用
- 在 Linux/Proton 环境下安装和管理该游戏 Mod

## 场景标签

 · 领域:游戏/本地 AI 接入

## 证据(README 行号)

> L3: Runs the game's chat AI with **Ollama** on this PC or a trusted PC over Tailscale. Choose an installed model and adj
> L39: 4. Open **Settings → Host → AI Backend → Ollama (Local / Tailscale)**.

## 星数曲线

```mermaid
xychart-beta
    title "LennonAmos/scam-with-your-friends-locally-running-ai 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `3edabcb29fae` · [字段定义](../../DATASET.md)*
