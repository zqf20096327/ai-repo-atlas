# yushui2022/Moltskin

⭐ 19 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/yushui2022/Moltskin) · [官网](https://github.com/yushui2022/Moltskin/releases) · 个人维护 · 中文 README

**面向社媒多账号运营的本地指纹浏览器与 AI 多窗口协同工具**

基于打过 41 个 C++ 补丁的自编译 Chromium 158 的反检测指纹浏览器，提供每窗口独立指纹（Canvas/WebGL/音频/字体/时区等）、本地 Fernet 加密账号库、内置 TOTP 二次验证与住宅代理解析。AI 侧提供多窗口并行编排（DeepSeek 模型驱动）、审批/自动/Solo 三种治理模式与每窗口隔离的 persona 记忆，并暴露 57 个 MCP 工具供 Claude Code、Codex、Cursor 等客户端接入。桌面版提供 macOS dmg 与 Windows 免安装 zip，也可源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自编译 Chromium 158 + 41 个 C++ 指纹补丁，含 CDP 隐身与 WebRTC 改写
- 多窗口并行 AI 编排与每窗口隔离 persona 记忆（SQLite 本地存储）
- 57 个 MCP 工具 + Python SDK，可对接主流编码代理客户端
- 内置 TOTP、生物拟人输入、多窗口同步与 Cookie 预热

## 适用场景

- 管理多个社媒账号的登录指纹与代理环境
- 让 AI 代理并行操作多个浏览器窗口发布内容
- 通过 MCP 将浏览器控制接入自己的代理工作流

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: ### Native Anti-Detect Fingerprint Browser · Multi-Window AI Studio
> L75: ### 3. Multi-Window Concurrent AI Studio (`DeepSeek V4.1 Flash` / `R1`)

## 星数曲线

```mermaid
xychart-beta
    title "yushui2022/Moltskin 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 6 --> 20
    line [7, 19]
```

2026-12-02 7 → 2026-12-03 19（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `afaaa78691a1` · [字段定义](../../DATASET.md)*
