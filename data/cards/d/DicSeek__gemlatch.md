# DicSeek/gemlatch

⭐ 591 · Rust · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/DicSeek/gemlatch) · 个人维护 · 中文 README

**把 Gemini 网页端变成编码子代理的 MCP 网关，节省主力代理额度**

以单个 Rust 二进制提供 MCP 网关，将 Gemini 网页端（开发者模式）接入本地编码流程：用户通过 ngrok/cloudflared 暴露 HTTPS 端点，在 gemini.google.com 开发者模式注册后，可在浏览器对话中让 Gemini 检查或编辑本地仓库，写入操作经 Gemini 原生 Allow/Deny 卡片确认。支持 --enable-delegate 后作为 Claude Code、Cursor、Codex、Antigravity 的异步子代理，Swarm 模式最多 8 路并发与 DAG 批处理。要求个人 Google 账号、英文(美国)界面与公网隧道。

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

- 官方 MCP 接入 Gemini 网页端开发者模式，单 Rust 二进制、无浏览器插件
- 最多 8 路并行 worker 与 DAG 批处理的 Swarm 模式
- 沙箱化补丁与回滚、allowlist.toml 权限矩阵与密钥脱敏
- gemlatch doctor 一键自检与沙箱回滚机制

## 适用场景

- 用 Gemini 网页端额度分担 Claude Code/Cursor 的多文件任务
- 让多个 Gemini worker 并行处理批量代码修改
- 在浏览器中通过对话让 AI 检查或编辑本地仓库

## 场景标签

`编码 Agent` `多智能体` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: Turn Gemini Web into your local coding agent — or an async subagent for **Claude Code**, **Cursor**, **Codex**, and
> L29:  Set your personal Google account language to **English (United States)**, enable **Gemini Apps Activity / History*
> L40: All advanced features — **Swarm Mode** (up to 8 concurrent workers & DAG batches), **Web Lead Mode** (`v0.8.0` dual

## 星数曲线

```mermaid
xychart-beta
    title "DicSeek/gemlatch 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 645
    line [42, 49, 59, 74, 87, 144, 253, 293, 341, 373, 400, 412, 455, 468, 475, 491, 507, 512, 521, 531, 540, 550, 559, 579, 590, 591, 591]
```

2026-12-04 42 → 2027-01-02 591（+549）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `074b8fd068e6` · [字段定义](../../DATASET.md)*
