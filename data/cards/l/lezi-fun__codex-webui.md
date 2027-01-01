# lezi-fun/codex-webui

⭐ 68 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lezi-fun/codex-webui) · 组织维护 · 中文 README

**连接 Codex app-server 的本地/局域网 WebUI 客户端**

非官方的浏览器界面，通过 WebSocket 桥接 `codex app-server --stdio`，在浏览器中使用 Codex 的真实线程、模型目录、流式响应、工具活动、审批请求、diff 与 token 用量。支持命令/文件变更/网络/权限的分级审批、Review 面板的 Unified/Split diff 与 Git Undo/Reapply、内置 PTY 终端、移动端布局与局域网密码登录。需 Bun 1.3+、Node.js 20+、已认证的 OpenAI Codex CLI，默认仅监听 localhost，Windows 未充分测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桥接真实 codex app-server，展示真实线程/模型/流式响应/审批
- 命令、文件变更、网络与权限的审批面板及分级授权（Allow once/Allow similar/session）
- Review diff 面板支持 Git Undo/Reapply，限制在配置的仓库根目录
- 内置 xterm.js PTY 终端与移动端响应式布局，局域网访问需密码认证

## 适用场景

- 在浏览器或手机上访问本机 Codex 会话
- 远程审批 Codex 执行的命令和文件修改并回看 diff
- 局域网多设备访问需密码保护的 Codex 界面

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3:  A local, LAN-accessible WebUI for the real Codex app-server.
> L17: Codex WebUI connects directly to `codex app-server --stdio` and exposes the local Codex experience through a respon

## 星数曲线

```mermaid
xychart-beta
    title "lezi-fun/codex-webui 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 49 --> 69
    line [50, 52, 53, 54, 55, 56, 57, 58, 60, 61, 62, 64, 65, 66, 68, 68]
```

2026-12-02 50 → 2027-01-01 68（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `4767e2a35577` · [字段定义](../../DATASET.md)*
