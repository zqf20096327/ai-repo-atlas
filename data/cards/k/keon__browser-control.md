# keon/browser-control

⭐ 3,169 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/keon/browser-control) · 个人维护

**给编码 agent 用的 Rust CLI：通过 CDP 驱动真实浏览器**

一个 Rust 编写的 shell 原生 CLI，通过 Chrome DevTools Protocol 驱动本地或远程浏览器，面向已有自身规划与重试循环的 coding agent 使用。提供页面快照、稳定元素引用（@e1/@e2）、CSS/坐标选择器、原始 CDP 与 eval 逃生通道、后台事件/网络/控制台记录、失败自动写入 trace，以及捆绑的领域技能文档。不内置 LLM，不依赖 MCP；命令输出紧凑文本或 JSON，可从 shell 管道组合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- snapshot 输出面向 LLM 的稳定 @e1/@e2 元素引用，可直接 click/act
- eval 与 cdp 子命令提供原始 CDP 逃生通道
- 隐藏 daemon 维护事件/网络/控制台内存环，命令失败自动写 trace 供 agent 自诊断
- 支持本地 Chrome 与 Browser Use/Steel/Hyperbrowser/Browserbase 等云浏览器会话，同一套命令

## 适用场景

- 让 coding agent 通过 shell 命令完成网页操作与信息读取
- 无 MCP 依赖的环境下给 agent 接入浏览器能力
- 用同一套命令切换本地与云端浏览器会话
- 基于 trace 与事件历史排查 agent 浏览器操作失败原因

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A tiny, fast Rust CLI that drives a real browser over the Chrome DevTools Protocol — built for coding agents.
> L25: - **Shell-native.** Every capability is a subcommand that prints compact text or JSON. No SDK, no long-running serv
> L219: `browser-control` is intentionally small: a shell-native Rust CLI around CDP, designed for coding agents that alre

## 星数曲线

```mermaid
xychart-beta
    title "keon/browser-control 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 3159 --> 3170
    line [3161, 3160, 3161, 3163, 3164, 3165, 3166, 3167, 3166, 3167, 3168, 3169, 3169]
```

2026-12-03 3,161 → 2027-01-01 3,169（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7832b8b062dc` · [字段定义](../../DATASET.md)*
