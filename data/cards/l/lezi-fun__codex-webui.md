# lezi-fun/codex-webui

⭐ 55 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/lezi-fun/codex-webui) · 个人维护 · 中文 README

**Codex app-server 的本地/局域网浏览器界面**

非官方社区项目，通过 WebSocket 桥接 `codex app-server --stdio`，在浏览器中提供 Codex 的本地使用界面：模型目录、线程会话、流式输出、工具执行审批（单次/相似/会话级）、统一与分栏 diff 审查（Git Undo/Reapply）、PTY 终端、受限文件浏览。默认仅监听 localhost，局域网访问需密码认证。需 Bun 1.3+、Node.js 20+、已认证的 OpenAI Codex CLI；支持 Docker Compose 部署与移动端布局。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 实时桥接 codex app-server：真实线程、模型目录与流式回合
- 命令/文件变更/网络/权限审批界面与审批作用域
- 基于 git apply 的 diff 审查 Undo/Reapply
- 真实 PTY 终端（xterm.js）与移动端响应式布局

## 适用场景

- 在浏览器或手机上使用本机已认证的 Codex
- 审批 Codex 的命令执行与文件修改后再放行
- 局域网内通过密码登录的 Web 界面访问 Codex

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  A local, LAN-accessible WebUI for the real Codex app-server.
> L17: Codex WebUI connects directly to `codex app-server --stdio` and exposes the local Codex experience through a respon

## 星数曲线

```mermaid
xychart-beta
    title "lezi-fun/codex-webui 星数(近 13 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-14", "2026-11-22", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 32 --> 57
    line [34, 44, 45, 46, 47, 48, 49, 50, 52, 53, 54, 55, 55]
```

2026-11-07 34 → 2026-12-07 55（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `573adfdfa502` · [字段定义](../../DATASET.md)*
