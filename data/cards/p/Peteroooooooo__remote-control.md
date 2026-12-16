# Peteroooooooo/remote-control

⭐ 317 · Rust · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/Peteroooooooo/remote-control) · 个人维护 · 中文 README

**单 exe 的 Windows 远程桌面/终端/AI Agent 跨设备控制工具**

基于 Rust 与 iroh 的 Windows 远程控制工具：单 exe 免账号运行，通过 QUIC 实现 P2P 直连，支持远程桌面（最高 144 fps、4:4:4、虚拟屏/隐私屏）、远程 PowerShell 终端、文件传输与 Android 端控制。AI 部分通过安装 Skill 使 Claude Code/Codex 可跨设备执行命令、传文件与操作桌面，并带本地审计日志与 --admin 提权开关。局限包括仅支持 Windows 10/11 被控、无免费公共中转、单向声音。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 exe 免账号，QUIC P2P 直连优先，支持自建 rc-relay 中转
- AI Agent/CLI：Claude Code、Codex 可跨设备跑命令、传文件、截屏与操控 UI
- 远程桌面支持 144 fps、4:4:4、虚拟屏、隐私屏与 Xbox 手柄
- deploy.toml 批量部署与远程配置管理

## 适用场景

- 跨网络远程控制家里的 Windows 电脑
- 手机/平板上远程操作电脑桌面与多屏切换
- 让 Claude Code/Codex 通过 AI 集成远程运维机器
- 运维场景批量部署与远程管理多台电脑

## 场景标签

 · 领域:远程访问/桌面工具

## 证据(README 行号)

> L8:  单 exe、P2P 直连优先的 Windows 远程桌面、终端与 AI Agent 跨设备控制工具
> L27: - **原生 AI Agent 与 CLI**：一键装 Skill，让 Claude Code、Codex 直接跨设备跑命令、传文件、截屏并操作 Windows 桌面软件，装后台服务后锁屏或无显示器也能运行。
> L56: - **平台覆盖窄**：桌面端目前只有 **Windows 10/11（x86_64）**，不支持 macOS、Linux 桌面端、Windows ARM64 与网页端；移动端正式版只有 **Android 10+（arm64）且

## 星数曲线

```mermaid
xychart-beta
    title "Peteroooooooo/remote-control 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 157 --> 331
    line [171, 180, 193, 200, 219, 317]
```

2026-12-10 171 → 2026-12-16 317（+146）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `5d1bcf60aa6e` · [字段定义](../../DATASET.md)*
