# RexVane/PiWeb

⭐ 14 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/RexVane/PiWeb) · [官网](https://github.com/RexVane/PiWeb#readme) · 个人维护 · 中文 README

**自托管桌面/移动端 Web UI，用于操作 Pi Coding Agent**

基于官方 @earendil-works/pi-* SDK 构建的开源自托管 Web UI，复用用户已有的 pi 设置、模型、技能、扩展与 MCP 配置。功能包括流式 AI 编码对话与工具调用、文件浏览与并排 diff、按轮次的 Git 历史增长树、会话分支/固定/导出，以及从 Claude Code、Codex、Cursor 等 11 个工具只读搜索并导入会话。支持 QR 码移动端配对与 Cloudflare 快速隧道，本地回环默认免登录，LAN 绑定时启用认证。需 Node.js ≥ 22.19.0。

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

- 自托管桌面/移动 Web UI，共享 ~/.pi/agent 与 pi CLI 配置
- 从 Claude Code、Codex、Cursor 等 11 个工具只读导入会话
- 按轮次 Git 历史增长树与并排 diff（hunk staging）
- QR 码移动配对与 Cloudflare 快速隧道

## 适用场景

- 在浏览器中通过 Web 界面使用 Pi Coding Agent 编码
- 把其他编码代理的历史会话导入统一检索
- 手机上远程查看和操作本地编码代理会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: **PiWeb** is an open-source, self-hosted desktop & mobile web UI built on the official `@earendil-works/pi-*` SDK, 
> L37: - **Session import** — Read-only search &amp; import from Claude Code, Codex, OpenCode, Cursor, Antigravity, Kimi C
> L39: - **Models, skills &amp; extensions** — Custom/built-in providers with thinking probing, MCP tools, package/skill t

## 星数曲线

```mermaid
xychart-beta
    title "RexVane/PiWeb 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-21", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-13 10 → 2027-01-02 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `8f0668866446` · [字段定义](../../DATASET.md)*
