# browseros-ai/BrowserOS

⭐ 14,630 · Rust · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/browseros-ai/BrowserOS) · [官网](https://BrowserOS.com) · 组织维护

**为 AI agent 打造的 Chromium 浏览器：让代理用你的登录会话干活**

基于 Chromium 分叉的桌面浏览器，定位为 agent 的运行载体：自动发现本机的 Claude Code、Codex、Cursor、VS Code 等 MCP 兼容代理并一键接入，让代理在用户真实登录会话中执行订机票、整理线索、对账等任务。每个代理拥有独立标签组，可并行运行，页面以短文本而非截图形式读取以降低 token 消耗，会话与历史保留在本机。提供 macOS/Windows/Linux 安装包及 Homebrew 安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.5 天,年发版 100,21 位贡献者
- 涨星:近 1 天 **+22**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 15,494(100 个 release)
- 平台:WINDOWS / MACOS / LINUX · 协议:MCP / OLLAMA

## 能力要点

- 自动发现并连接本机 MCP 兼容代理（Claude Code、Codex、Cursor、Zed 等）
- 代理在用户真实登录会话中运行，独立标签组互不干扰
- 页面以短文本读取而非截图，README 声称 token 消耗更低
- Chromium 分叉，兼容 Chrome 扩展与书签一键导入

## 适用场景

- 让编码代理直接操作我已登录的网页完成部署验证
- 并行运行多个代理分别处理销售线索、账单核对等任务
- 把 Chrome 的登录状态和扩展迁移过来给代理使用

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4: Put Claude Code, Codex, Cursor, and OpenCode to work on your real tasks. BrowserOS neo connects to the agents you al
> L29: 3. **Automatically connects to your agents.** neo finds Claude Code, Codex, Cursor, VS Code and more on your machin
> L42: How BrowserOS neo works: it connects to your LLM apps, runs many agents side by side, keeps your data on your compu

## 星数曲线

```mermaid
xychart-beta
    title "browseros-ai/BrowserOS 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 14250 --> 14634
    line [14282, 14303, 14316, 14328, 14339, 14345, 14354, 14368, 14381, 14401, 14416, 14432, 14441, 14452, 14465, 14488, 14504, 14522, 14530, 14539, 14548, 14560, 14566, 14582, 14592, 14602, 14602]
```

2026-11-08 14,282 → 2026-12-08 14,602（+320）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `76d899befc7e` · [字段定义](../../DATASET.md)*
