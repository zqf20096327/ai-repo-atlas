# Blockether/spel

⭐ 76 · Clojure · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Blockether/spel) · [官网](https://blockether.github.io/spel/) · 组织维护

**终端控制浏览器的单二进制 CLI，基于 Playwright Java 的 Clojure 封装**

spel 是一个命令行工具，可在终端打开页面、点击、填表、截图、抓取内容并运行 E2E 测试，底层封装 Playwright Java 并以 Clojure 提供。后台守护进程保持浏览器会话在多条命令间持续；页面以结构化无障碍快照呈现并按编号引用元素；支持录制会话生成 Clojure 测试、Allure 报告与网络流量检查。发布为约 71 MB 单文件原生二进制（macOS/Linux，通过 GitHub Releases 下载），同时以 Clojure 库形式发布到 Clojars；二进制未经 Apple 签名，macOS 需移除隔离属性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件二进制，无需 Node.js 与 node_modules
- 后台守护进程维持持久浏览器会话，多会话可并行
- 无障碍快照按编号引用元素，支持录制会话自动生成 Clojure 测试
- 支持 Chromium/Firefox/WebKit 三引擎、Allure 报告与 API 流量断言

## 适用场景

- 在终端或脚本中自动化浏览器操作与页面抓取
- 编写并运行 E2E 测试并在 CI 中以 headless 模式出报告
- 从命令行访问企业代理（Zscaler 等）环境下的浏览器安装
- 自动化 iOS 模拟器上的应用或可检视的 WKWebView

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3:  spel - A command-line tool that lets you control a browser from the terminal.
> L26: **spel is a command-line tool that controls a real browser.** You type commands in your terminal, and spel opens pa
> L67: spel wraps Playwright Java with idiomatic Clojure: maps for options, anomaly maps for errors, `with-*` macros for l

## 星数曲线

```mermaid
xychart-beta
    title "Blockether/spel 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17"]
    y-axis "stars" 73 --> 77
    line [74, 75, 74, 75, 76, 76]
```

2026-11-18 74 → 2026-12-17 76（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `2a69cccdd313` · [字段定义](../../DATASET.md)*
