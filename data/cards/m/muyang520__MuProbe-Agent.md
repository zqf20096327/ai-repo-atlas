# muyang520/MuProbe-Agent

⭐ 280 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/muyang520/MuProbe-Agent) · [官网](https://muprobe.com) · 个人维护 · 中文 README

**移动逆向工作台：投屏抓包编解码与 AI 协同逆向闭环**

基于 Rust + Tauri v2 + Go + C/SDL2 的跨平台桌面客户端，面向移动应用安全审计与协议分析研究者。核心模块包括 Android/越狱 iOS 真机 60FPS 同屏群控、自研 MuProxy 全协议抓包改包内核（HTTP/HTTPS/gRPC/WebSocket/QUIC 等）、85 种算子编解码工作台与 curl 转 21 语言沙箱执行，并内置 18 款 AI 命令行/桌面客户端统一配置中枢与 10 套开源移动逆向 SKILL.md 及零依赖 Python/Frida 脚本。限制：越狱 iOS 功能依赖已越狱设备，未越狱 iOS 仅支持 USB 画面查看。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Android/越狱 iOS 60FPS 多机同屏群控与免 Frida 砸壳
- MuProxy 抓包内核：单端口复用多协议、9 合 1 规则引擎与 A/B 差分改包
- 18 款 AI 客户端配置中枢，双模切换零侵入/全局接管
- 10 套 SKILL.md 逆向 Skills，Python 脚本仅用标准库

## 适用场景

- 对授权 App 做安全审计与协议签名还原
- 多台真机同屏群控与抓包改包联调
- 在外部 AI CLI 工具中安装移动逆向 Skills

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  AI 真机同屏移动逆向工作台 · Android / iOS 60FPS 多机同屏 × 全协议抓包改包 × 18 款 AI Agent 协同中枢 × 三栏编解码与可运行 cURL 沙箱 × 10 大防幻觉移动逆向 Skills
> L33: |**1. 双平台 60FPS 原生同屏群控**|支持越狱 iOS（Rootless / RootHide / Rootful 免 Token Wi-Fi & USB 即连，配套 `muprobe_agent v1.0.0`）、未
> L35: |**3. 18 款 AI 客户端配置中枢与双模工作台**|统一管理 `Claude Code`、`Codex`、`Antigravity`、`ZCode`、`WorkBuddy`、`Gemini CLI`、`OpenCode`、

## 星数曲线

```mermaid
xychart-beta
    title "muyang520/MuProbe-Agent 星数(近 5 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 0 --> 307
    line [9, 164, 208, 233, 280]
```

2026-12-25 9 → 2026-12-30 280（+271）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `07e319972705` · [字段定义](../../DATASET.md)*
