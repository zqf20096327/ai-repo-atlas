# DicSeek/gemlatch

⭐ 521 · Rust · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/DicSeek/gemlatch) · 个人维护 · 中文 README

**把 Gemini 网页端接入 MCP 的编码代理网关，省主力模型额度**

以单个 Rust 二进制提供的 MCP 网关，将个人 Google 账号的 Gemini 网页端变成本地编码代理或宿主代理的异步子代理。通过 ngrok/cloudflared 暴露 HTTPS 端点接入 Gemini Developer Mode，提供最多 8 路并行的 Swarm 模式、DAG 批次、沙箱化补丁与回滚、密钥脱敏与恢复限制。支持以 install-rule 为 Claude Code、Cursor、Codex、Antigravity 配置委派规则。要求公共 HTTPS 隧道与英文美区界面。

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

- 单 Rust 二进制运行，无浏览器插件
- 最多 8 路并行 worker 与 DAG 批次的 Swarm 模式
- 写入触发 Gemini 原生 Allow/Deny 卡片，沙箱化补丁与回滚
- gemlatch doctor 一条命令自检环境

## 适用场景

- 用 Gemini 网页端额度承担多文件编码任务以节省主力模型额度
- 在 Claude Code/Cursor/Codex 中把任务委派给异步子代理
- 本地通过对话让 Gemini 检查或修改仓库代码

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: Turn Gemini Web into your local coding agent — or an async subagent for **Claude Code**, **Cursor**, **Codex**, and
> L29:  Set your personal Google account language to **English (United States)**, enable **Gemini Apps Activity / History*

## 星数曲线

```mermaid
xychart-beta
    title "DicSeek/gemlatch 星数(近 21 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 571
    line [13, 26, 42, 49, 59, 74, 87, 144, 253, 293, 341, 373, 400, 412, 455, 468, 475, 491, 507, 512, 521]
```

2026-12-02 13 → 2026-12-24 521（+508）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9ec972766caa` · [字段定义](../../DATASET.md)*
