# Blockether/spel

⭐ 75 · Clojure · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/Blockether/spel) · [官网](https://blockether.github.io/spel/) · 组织维护

**终端控制浏览器的单二进制 CLI：开页/点击/截图/抓取/E2E 测试**

基于 Playwright Java 的 Clojure 封装，提供原生 CLI 单二进制（约 71 MB），通过 shell 命令打开页面、点击、填表、截图、读取内容并输出 Markdown；后台守护进程保持浏览器会话跨命令复用，支持 Chromium/Firefox/WebKit 三引擎、无障碍快照按编号引用元素、会话录制生成 Clojure 测试、Allure 报告与 HTTP 流量断言，另以 Clojure 库形式发布到 Clojars。适用对象是需要从终端或脚本自动化浏览器、编写 E2E 测试并在 CI 运行的开发者。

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

- 单文件原生二进制 CLI，无需 Node.js 与 npm 依赖
- 后台守护进程保持持久浏览器会话，支持多会话并行
- 录制浏览器会话自动生成 Clojure 测试，附 Allure 报告与网络检查
- 无障碍快照以编号引用页面元素，支持 eval-sci 内联 Clojure 脚本

## 适用场景

- 从终端命令行抓取页面内容并转成 Markdown
- 编写并运行 E2E 测试，在 CI 中无头执行并输出报告
- 为脚本或 AI agent 提供可编程的浏览器操作命令
- 拦截并断言 HTTP 流量做 API 测试

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L26: **spel is a command-line tool that controls a real browser.** You type commands in your terminal, and spel opens pa
> L39: - **No Node.js, no `node_modules`, no 100 MB binary downloads.** spel is a single self-contained binary (~71 MB). I
> L67: spel wraps Playwright Java with idiomatic Clojure: maps for options, anomaly maps for errors, `with-*` macros for l

## 星数曲线

```mermaid
xychart-beta
    title "Blockether/spel 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-12-04", "2026-12-05"]
    y-axis "stars" 70 --> 76
    line [71, 72, 73, 74, 75, 75]
```

2026-11-02 71 → 2026-12-05 75（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 low · 依据 README sha `50ee752f3b71` · [字段定义](../../DATASET.md)*
