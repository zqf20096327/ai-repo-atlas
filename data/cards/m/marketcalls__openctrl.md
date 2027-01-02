# marketcalls/openctrl

⭐ 14 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/marketcalls/openctrl) · [官网](https://openctrl.in) · 组织维护

**语音/指令驱动的桌面 AI 代理，替用户操作既有应用**

用 Rust 编写的开源桌面应用（macOS、Windows，Linux 在计划中），通过自然语言与语音指令执行打开应用、点击、输入、填表、移动文件、整理窗口等操作，还能编写小程序、回答屏幕内容、转录本地语音。机制上复用用户已有的编码代理账号（Claude Code 等）、MCP 服务器反向接入，或用户自备 API key 的约 90 种服务；支持本地语音识别，付费/删除/发送前需确认，Esc 双击即停。当前为 0.1.0 早期版本，基准测试尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 复用已有 Claude Code/Codex 等编码代理账号，无需另配 key
- MCP 服务器模式：编码代理可经 openctrl 操作屏幕应用
- 内置本地语音识别（英/西/意/葡），边说边启动应用
- 可记忆已成功的任务，重复执行无需 AI；简单命令本地即时执行

## 适用场景

- 用语音或文字让 AI 替我操作桌面应用完成点击、填表、整理文件
- 让编码代理直接控制我屏幕上的应用
- 离线环境下用本地语音识别控制电脑

## 场景标签

`GUI 自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L8: Tell your computer what you want done, and openctrl does it in the apps you already use.
> L33: - **Work your apps for you:** open, click, type, fill in forms, move files, arrange windows
> L50: - **Your own Claude Code, Codex, Antigravity or OpenCode.** openctrl uses it with the sign-in that it has. You ente

## 星数曲线

```mermaid
xychart-beta
    title "marketcalls/openctrl 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 10
    line [4, 9, 9]
```

2026-12-31 4 → 2027-01-02 9（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a306d64f4901` · [字段定义](../../DATASET.md)*
