# lezi-fun/codex-webui

⭐ 65 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/lezi-fun/codex-webui) · 个人维护 · 中文 README

**给 Codex CLI 用户的本地/局域网浏览器界面**

非官方社区项目，通过 stdio JSON-RPC 连接 OpenAI Codex app-server，将本地 Codex 体验暴露为响应式浏览器界面：保留真实线程、模型目录、流式输出、工具活动、审批请求（Allow once/Allow similar/session 级）、diff 审查（Git Undo/Reapply）与 token 用量。默认仅监听 localhost，局域网访问需首次运行密码设置（scrypt 存储）或环境变量注入。依赖 Bun 1.3+、Node.js 20、已认证的 Codex CLI；macOS/Linux 推荐运行，Windows 未完整测试。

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

- WebSocket 桥接真实 codex app-server，含审批、流式工具与 diff 审查
- 局域网密码登录（scrypt 凭据存储）与访问令牌兼容 Basic/Bearer 客户端
- xterm.js 驱动的真实 PTY 终端，支持 256 色 ANSI 与交互式 Vim
- 提供 Docker Compose 本地容器部署方式

## 适用场景

- 在浏览器中操作 Codex 并逐条审批命令与文件修改
- 手机或平板上通过局域网访问本地编码会话
- 用 Git Undo/Reapply 审查并回滚 Codex 的代码改动

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: Codex WebUI connects directly to `codex app-server --stdio` and exposes the local Codex experience through a respon
> L15: > This is an **unofficial community project**. It is not affiliated with, endorsed by, or maintained by OpenAI. Ope

## 星数曲线

```mermaid
xychart-beta
    title "lezi-fun/codex-webui 星数(近 17 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 46 --> 66
    line [47, 48, 49, 50, 52, 53, 54, 55, 56, 57, 58, 60, 61, 62, 64, 65, 65]
```

2026-11-27 47 → 2026-12-26 65（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `06faf06f8e24` · [字段定义](../../DATASET.md)*
