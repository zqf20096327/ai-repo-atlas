# panzeyu2013/dsh-chamber

⭐ 14 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/panzeyu2013/dsh-chamber) · [官网](https://github.com/panzeyu2013/dsh-chamber/releases) · 个人维护 · 中文 README

**DeepSeek Harness 桌面连接管理器：统一管理本地与远程 dsh 实例**

面向 dsh（DeepSeek Harness）用户的桌面连接管理器：本地实例打开即自动托管，远程服务器经 SSH 隧道（应用自动建隧道并管理远端 systemd）或认证 Gateway 接入，多来源实例在同一窗口的 dsh 原生侧边栏统一导航。macOS 为 Swift/AppKit 原生壳（Apple Silicon），Windows 为 Electron 壳，页面复用 dsh 官方前端；控制面只做托管、反代与静态服务，凭据以 0600 文件本机保存。macOS/Linux Electron 已按用户裁决移除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 远程 SSH 隧道接入与认证 Gateway 两种服务器接入方式
- 本地 + 远程多实例同窗统一导航（N-ctx）
- macOS Swift/AppKit 原生壳，页面 100% 复用 dsh 官方前端
- 运行时版本管理（热重载）与 Git Worktree 生命周期管理

## 适用场景

- 在多台服务器上运行 dsh 实例并从一个桌面窗口统一接入
- 把 dsh 以认证形态部署到公网供团队访问
- 本地开箱即用托管 dsh 且免命令行操作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: dsh（DeepSeek Harness）的桌面连接管理器：把本机与任意多台服务器的dsh实例收进一个原生窗口——本地打开即用，远程经SSH隧道或认证Gateway一键接入，全部来源共用同一条dsh原生侧边栏与官方前端。
> L10: macOS版本采用 **Swift/AppKit原生壳**：窗口、菜单、托盘、通知、Dock角标、深链、文件对话框、隐藏/恢复与Sparkle应用内更新都在Swift侧实现；业务由随包分发的Node sidecar承载；页面100
> L24: - **远程是一等来源** —— 本地实例只是第一个来源：远程服务器经SSH隧道接入（应用自动建隧道并管理远端systemd），公网/团队场景经认证Gateway接入；两者与本地实例在同一条dsh原生侧边栏里平等列出。

## 星数曲线

```mermaid
xychart-beta
    title "panzeyu2013/dsh-chamber 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0131843055f5` · [字段定义](../../DATASET.md)*
