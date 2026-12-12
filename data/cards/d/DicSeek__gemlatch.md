# DicSeek/gemlatch

⭐ 293 · Rust · GPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/DicSeek/gemlatch) · 个人维护 · 中文 README

**把 Gemini 网页端接入为本地 Coding Agent 或 Claude Code 等宿主的子代理**

以单个 Rust 二进制提供的本地网关：通过 Google 官方 Custom MCP Apps / Gemini Developer Mode，将 Gemini Web 连接到本地仓库。默认安全模式暴露 8 个锁定在 --root 下的沙盒工具（快照、代码检索、safe_patch、回滚等）；启用 --enable-delegate 后增加 CDP 编排，让 Claude Code、Cursor、Antigravity 委派任务并在等待期间不消耗宿主 token，返回 ≤3 KiB JSON 报告。运行前提包括美国区个人 Google 账号、英文界面与公网 HTTPS 隧道（ngrok/cloudflared）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于官方 MCP Streamable HTTP，零插件，单 Rust 二进制
- 默认模式 8 个沙盒工具：快照、检索、safe_patch、原子回滚
- delegate 模式下宿主代理 0 token 等待，返回 ≤3 KiB JSON 报告
- install-rule 支持为 antigravity/claude/cursor 写入委派规则

## 适用场景

- 用 Gemini Web 直接对本地仓库做代码检索与补丁
- 让 Claude Code/Cursor 把多文件侦查或编辑委派出去省额度
- 需要沙盒补丁与回滚的低风险本地代理任务

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: Let Claude Code, Cursor, or Antigravity delegate heavy repo work to Gemini Web while spending `0` host tokens waitin
> L54: ### Local Coding Agent (Default Safe Mode)

## 星数曲线

```mermaid
xychart-beta
    title "DicSeek/gemlatch 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 0 --> 277
    line [13, 26, 42, 49, 59, 74, 87, 144, 253]
```

2026-12-02 13 → 2026-12-12 253（+240）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `8eead3906fee` · [字段定义](../../DATASET.md)*
