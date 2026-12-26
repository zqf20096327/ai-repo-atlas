# muyang520/MuProbe-Agent

⭐ 164 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/muyang520/MuProbe-Agent) · [官网](https://muprobe.com) · 个人维护 · 中文 README

**移动逆向安全审计的 AI 同屏工作台，集成投屏抓包与 AI 客户端管理**

基于 Rust + Tauri v2 + Go + C/SDL2 构建的桌面客户端，面向 Android/iOS 应用安全审计与协议分析场景。核心模块包括：真机 60FPS 多机同屏群控、自研 MuProxy 全协议抓包内核（MITM/WebSocket/gRPC/QUIC）、18 款 AI CLI 客户端统一配置中枢（多 Key 轮询、凭证脱敏、MCP 总线）、85 算子编解码工作台与可运行 cURL 沙箱。仓库另开源 10 套移动逆向 SKILL.md 与仅用 Python 标准库的配套脚本。使用需遵守授权审计合规声明。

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

- Android/iOS 真机 60FPS 同屏群控与免 Frida 砸壳
- MuProxy 内核：HTTP/HTTPS/WebSocket/gRPC/SOCKS5/QUIC 同端口复用抓包改包
- 18 款 AI 客户端配置中枢：多 Key 轮询、凭证脱敏、:18099/mcp 动态总线
- 10 套开源移动逆向 Skills 与零依赖 Python 初筛脚本

## 适用场景

- 对授权的移动 App 做安全审计与协议分析
- 多台真机同屏投屏与批量群控操作
- 抓包后把报文送 AI 生成还原代码并在沙箱验证
- 在外部 AI CLI 工具中安装移动逆向 Skills

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  AI 真机同屏移动逆向工作台 · Android / iOS 60FPS 多机同屏 × 全协议抓包改包 × 18 款 AI Agent 协同中枢 × 三栏编解码与可运行 cURL 沙箱 × 10 大防幻觉移动逆向 Skills
> L33: |**1. 双平台 60FPS 原生同屏群控**|支持越狱 iOS（Rootless / RootHide / Rootful 免 Token Wi-Fi & USB 即连，配套 `muprobe_agent v1.0.0`）、未
> L35: |**3. 18 款 AI 客户端配置中枢与双模工作台**|统一管理 `Claude Code`、`Codex`、`Antigravity`、`Gemini CLI`、`OpenCode`、`Kimi Code`、`Qoder`、

## 星数曲线

```mermaid
xychart-beta
    title "muyang520/MuProbe-Agent 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 179
    line [9, 164]
```

2026-12-25 9 → 2026-12-26 164（+155）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `be7fd20fa623` · [字段定义](../../DATASET.md)*
