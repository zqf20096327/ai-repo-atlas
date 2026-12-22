# greekr4/rever-browser

⭐ 85 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/greekr4/rever-browser) · [官网](https://github.com/greekr4/rever-browser/releases/latest) · 个人维护

**供编程 agent 驱动的 Web API 逆向工程桌面浏览器**

用 Rust 编写的 macOS（Apple Silicon）桌面浏览器，GPUI 窗口承载 Servo 引擎。用户在普通标签页浏览网站，agent 在同一标签页中执行请求分析与逆向操作：网络层实时记录请求与 WebSocket 消息，生成 API Map，搜索与反混淆 JS bundle、恢复 source map、反编译 WASM、挂钩 Web Crypto，可用标签页自身 cookie/TLS 重放编辑请求，支持宏自动化与红队模式报告。内置 agent 依赖 PATH 上的 claude（Claude Code）；仅支持 macOS Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 引擎网络层实时捕获所有请求与 WebSocket 消息并生成 API Map
- JS 反混淆、source map 恢复、WASM 反编译与 Web Crypto 钩子
- 以标签页自身 cookie/TLS 重放并编辑请求，可导出 CLI 命令或 Python 代码
- 通过 revb install 将 rever skill 写入 Claude Code/Codex 技能目录供外部 agent 调用

## 适用场景

- 分析网站的 API 请求结构并解释各端点
- 调试与重放带登录态的 API 请求
- 对 JavaScript bundle 做反混淆与源码恢复
- 授权范围内的 API 红队测试并生成报告

## 场景标签

`浏览器自动化` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L3: ### A browser for reverse-engineering web APIs with your coding agent
> L10: You ask in the chat. The agent searches Wikipedia in the real tab, opens the results page and explains the search A
> L43: This links `~/.local/bin/revb` to the app's CLI and writes the `rever` skill to `~/.claude/skills` (and `~/.codex/s

## 星数曲线

```mermaid
xychart-beta
    title "greekr4/rever-browser 星数(近 15 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 59 --> 87
    line [61, 62, 63, 65, 73, 74, 75, 76, 77, 78, 79, 81, 82, 84, 85]
```

2026-11-23 61 → 2026-12-22 85（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `60fc46aebbc4` · [字段定义](../../DATASET.md)*
