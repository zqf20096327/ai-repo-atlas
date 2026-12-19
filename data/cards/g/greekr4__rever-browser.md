# greekr4/rever-browser

⭐ 82 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/greekr4/rever-browser) · [官网](https://github.com/greekr4/rever-browser/releases/latest) · 个人维护

**供编码 agent 驱动的逆向 Web API 浏览器**

用 Rust 编写的桌面浏览器：GPUI 窗口承载 Servo 引擎，用户在真实标签页浏览站点，AI agent 在同一浏览器内操作该标签页发出的网络请求。引擎网络层记录全部请求与 WebSocket 消息，生成 API Map；支持 JS bundle 去混淆、WASM 反编译、Web Crypto 钩子捕获密钥；可携带原标签页 cookies 与 TLS 重放并修改请求，导出为 CLI 命令或 Python 代码，另有 Red Team 模式生成 findings 报告。仅支持 macOS Apple Silicon，可下载签名 dmg 或从源码构建。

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

- 共享真实标签页，用户可见 agent 每一步操作
- 引擎网络层实时捕获请求与 WebSocket 消息并生成 API Map
- JS 去混淆、source map 恢复、WASM 反编译与 Web Crypto 钩子
- 外部 agent（Claude Code/Codex）经 revb CLI 接入，按进程区分权限并屏蔽凭据头

## 适用场景

- 调试与理解站点背后的 Web API 调用
- 让编码 agent 分析页面流量并重放请求
- 授权范围内的安全研究与集成工作

## 场景标签

`浏览器自动化` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L16: rever is a desktop browser written in Rust. A GPUI window hosts the Servo engine. You browse a site in a normal tab
> L18: - **One shared browser.** You see every step the agent takes in the real tab.

## 星数曲线

```mermaid
xychart-beta
    title "greekr4/rever-browser 星数(近 16 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 54 --> 84
    line [56, 60, 61, 62, 63, 65, 73, 74, 75, 76, 77, 78, 79, 81, 82, 82]
```

2026-11-20 56 → 2026-12-19 82（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d9c5a78296fd` · [字段定义](../../DATASET.md)*
