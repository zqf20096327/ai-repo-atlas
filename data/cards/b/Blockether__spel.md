# Blockether/spel

⭐ 75 · Clojure · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/Blockether/spel) · [官网](https://blockether.github.io/spel/) · 组织维护

**终端里控制浏览器的 CLI：自动化、抓取、E2E 测试与报告**

基于 Playwright Java 的 Clojure 封装，提供单一自包含原生二进制 CLI。用户在终端命令控制真实浏览器：打开页面、点击、填表、截图、读取/转 Markdown、抓取内容，支持后台守护进程保持会话、可访问性快照按编号引用元素、录制会话生成 Clojure 测试、Allure 报告与网络流量检查、API 测试，支持 Chromium/Firefox/WebKit 三引擎，并可经 Appium/XCUITest 驱动 iOS 模拟器。也以 Clojure 库形式发布到 Clojars，支持 eval-sci 内联脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一自包含二进制（约 71 MB），无需 Node.js/npm 依赖
- 后台守护进程保持浏览器会话，多会话并行
- 可访问性快照按编号引用元素，录制会话自动生成测试
- Allure 报告含 trace、截图与网络流量检查

## 适用场景

- 从终端或脚本自动化浏览器操作与页面抓取
- 编写并运行 E2E 测试，在 CI 中无头执行并输出报告
- 为 agent 场景提供命令行浏览器控制

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3:  spel - A command-line tool that lets you control a browser from the terminal.
> L26: **spel is a command-line tool that controls a real browser.** You type commands in your terminal, and spel opens pa

## 星数曲线

```mermaid
xychart-beta
    title "Blockether/spel 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-12-04", "2026-12-07"]
    y-axis "stars" 70 --> 76
    line [71, 72, 73, 74, 75, 75]
```

2026-11-07 71 → 2026-12-07 75（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `7e797039f372` · [字段定义](../../DATASET.md)*
