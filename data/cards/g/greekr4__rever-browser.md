# greekr4/rever-browser

⭐ 82 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/greekr4/rever-browser) · [官网](https://github.com/greekr4/rever-browser/releases/latest) · 个人维护

**让编程 agent 在真实标签页逆向 Web API 的桌面浏览器**

Rust 编写的 macOS 桌面浏览器，GPUI 窗口承载 Servo 引擎。用户在正常标签页浏览网站，agent 操作同一标签页中的请求：网络层记录全部请求与 WebSocket 消息，API Map 列出并对比端点，支持搜索与去混淆 JavaScript bundle、恢复 source map、反编译 WASM、Hook Web Crypto 捕获密钥与签名，可用原 cookies 与 TLS 重放编辑请求，并将可用流程导出为宏、CLI 命令或 Python 代码。内置 agent 依赖 PATH 上的 claude；外部 agent 只能读取页面与流量，写入类操作被拒绝。仅支持 Apple Silicon。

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

- 同一浏览器内共享真实标签页，agent 每步操作可见
- 引擎网络层实时记录请求与 WebSocket 消息并生成 API Map
- JavaScript 去混淆、source map 恢复、WASM 反编译、Web Crypto Hook
- 以原 cookies/TLS 重放请求，导出 CLI 命令或 Python 代码

## 适用场景

- 调试与逆向自己有权限测试的网站 API
- 让编程 agent 在真实标签页中探索并解释接口行为
- 把可行的 API 调用流程导出为 Python 代码复用

## 场景标签

`浏览器自动化` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L16: rever is a desktop browser written in Rust. A GPUI window hosts the Servo engine. You browse a site in a normal tab
> L33: The built-in agent needs `claude` (Claude Code) on your PATH. Install `webcrack` if you want JavaScript deobfuscati

## 星数曲线

```mermaid
xychart-beta
    title "greekr4/rever-browser 星数(近 16 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 53 --> 84
    line [55, 56, 60, 61, 62, 63, 65, 73, 74, 75, 76, 77, 78, 79, 81, 82]
```

2026-11-19 55 → 2026-12-18 82（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `37157f37c23e` · [字段定义](../../DATASET.md)*
