# zeeekh35k/moli

⭐ 379 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/zeeekh35k/moli) · [官网](https://zeeekh35k.github.io/moli/) · 个人维护

**面向 AI agent 的轻量无头浏览器，输出 Markdown 与语义树**

用 Rust 编写的无头浏览器，面向 agent 工作负载：默认跳过布局与渲染，将页面输出为 Markdown 和紧凑语义树，支持 CDP 协议使现有 Playwright 脚本可直接连接，README 声明内存占用小、页面加载快。通过 git clone 获取源码后以 Python 模块方式运行，README 含 quick start 示例与 FAQ，许可证为 MIT。README 未给出安装包或 pip 安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 输出 Markdown + 紧凑语义树，默认跳过布局/渲染
- 支持 CDP 协议，现有 Playwright 脚本可连接
- 纯 Rust 实现，以 Python 模块方式调用
- MIT 许可，本机自托管运行

## 适用场景

- 让本地 agent 读取网页内容并转为 Markdown
- 复用现有 Playwright 脚本对接无头浏览器
- 在自托管环境中抓取页面语义结构

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Lightweight headless browser for AI agents — Markdown + compact semantic tree**
> L20: - Pure-Rust headless browser built for agent workloads
> L22: - Speaks CDP so existing Playwright scripts can connect

## 星数曲线

```mermaid
xychart-beta
    title "zeeekh35k/moli 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 378 --> 382
    line [381, 379]
```

2026-12-26 381 → 2026-12-27 379（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `ee1b54ba8639` · [字段定义](../../DATASET.md)*
