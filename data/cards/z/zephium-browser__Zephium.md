# zephium-browser/Zephium

⭐ 1,422 · Rust · MPL-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/zephium-browser/Zephium) · [官网](https://zephium.app) · 组织维护

**面向用户与 AI agent 的开源浏览器与工作画布**

基于 Rust 与系统原生 WebView（macOS WebKit / Windows WebView2）的开源浏览器，非 Chromium/Firefox 分叉。核心功能：原生广告与跟踪拦截、Chrome 扩展安装、标签页休眠、任务/笔记/时间统计内置。AI 部分：Work 画布让 agent 并行执行多步任务并把结果留在画布上，Ask Zephium 侧边栏助手可读取并操作当前页面。通过用户自有 API key 或 Zephium AI 接入多家模型。提供 macOS/Windows 安装包，可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Work 画布：agent 并行浏览实时网页，步骤与结果（表格/图表/图/代码）留在画布
- 接入多家模型：自有 key（Anthropic/OpenAI/Gemini 等）或本地 Ollama/LM Studio/OpenAI 兼容服务
- 基于 Brave adblock-rust 的原生广告与跟踪拦截，支持 Chrome Web Store 扩展
- 内置任务、Markdown 笔记与本地浏览时间统计

## 适用场景

- 用自然语言让 agent 代为完成调研、比价、排查等网页多步任务
- 在侧边栏让 AI 读取并操作当前页面内容
- 以非 Chromium 内核浏览器配合广告拦截与扩展使用

## 场景标签

`浏览器自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L42: Zephium is an open-source browser built in Rust on your operating system's own
> L48: One switch away is **Work**. Your work already happens in the browser, where
> L54: Describe an outcome in your own words: plan a trip, compare vendors, design a

## 星数曲线

```mermaid
xychart-beta
    title "zephium-browser/Zephium 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1270 --> 1430
    line [1283, 1328, 1332, 1340, 1344, 1352, 1355, 1360, 1364, 1368, 1371, 1377, 1382, 1380, 1381, 1383, 1390, 1391, 1395, 1397, 1401, 1405, 1411, 1410, 1412, 1417]
```

2026-11-25 1,283 → 2026-12-24 1,417（+134）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `5b1f208a2e06` · [字段定义](../../DATASET.md)*
