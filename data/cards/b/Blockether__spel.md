# Blockether/spel

⭐ 77 · Clojure · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Blockether/spel) · [官网](https://blockether.github.io/spel/) · 组织维护

**终端浏览器自动化 CLI：命令行控制真实浏览器与 E2E 测试**

基于 Playwright Java 的 Clojure 封装，以单个自包含二进制（约 71MB）提供，无需 Node.js 与 npm 依赖。通过 shell 命令打开页面、点击、填表、截图、读取内容并生成 Markdown；后台守护进程保持浏览器会话跨命令持久化；提供带编号引用的可访问性快照、会话录制转 Clojure 测试生成、Allure 报告含网络检查、API 测试与多会话并行，支持 Chromium/Firefox/WebKit 三引擎及 iOS Appium 控制。亦作为 Clojure 库发布于 Clojars。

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

- 单二进制免 Node.js 环境，后台守护进程保持浏览器会话持久
- 可访问性快照按编号引用元素，避免脆弱 CSS 选择器
- 录制浏览器会话自动生成 Clojure E2E 测试与 Allure 报告
- 内置 API 测试：拦截并检查 HTTP 流量

## 适用场景

- 从终端或脚本自动化浏览器操作与页面抓取
- 生成并在 CI 中以 headless 模式运行 E2E 测试
- 为 AI agent 提供浏览器控制命令行工具

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L26: **spel is a command-line tool that controls a real browser.** You type commands in your terminal, and spel opens pa
> L39: - **No Node.js, no `node_modules`, no 100 MB binary downloads.** spel is a single self-contained binary (~71 MB). I
> L67: spel wraps Playwright Java with idiomatic Clojure: maps for options, anomaly maps for errors, `with-*` macros for l

## 星数曲线

```mermaid
xychart-beta
    title "Blockether/spel 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-23", "2026-12-24"]
    y-axis "stars" 73 --> 78
    line [74, 75, 74, 75, 76, 77, 77]
```

2026-11-25 74 → 2026-12-24 77（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 low · 依据 README sha `e2c9c48ddeda` · [字段定义](../../DATASET.md)*
