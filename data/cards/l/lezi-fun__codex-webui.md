# lezi-fun/codex-webui

⭐ 61 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/lezi-fun/codex-webui) · 组织维护 · 中文 README

**本地/局域网浏览器界面：在网页中操作 Codex 编码代理**

非官方社区项目，通过 WebSocket 桥接 `codex app-server --stdio`，将本地 Codex CLI 的会话以响应式网页形式呈现：真实线程、流式回复、工具活动、命令/文件更改/网络/权限审批卡、diff 审阅（统一/分栏视图，Git 驱动的 Undo/Reapply）、令牌用量与配额显示。默认仅绑定 localhost，局域网访问需首次运行密码设置（scrypt 存储凭证）或访问令牌。要求 Bun 1.3+、Node.js 20、已认证的 Codex CLI 与 Git；支持 Docker Compose 部署与移动端布局。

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

- 桥接真实 codex app-server，提供流式回复与真实审批流程
- 命令/文件更改/网络/权限四类审批界面，支持 Allow once 与会话级授权
- diff 审阅支持 Git Undo/Reapply，限制在配置的仓库根内
- 移动端响应式布局与局域网密码登录

## 适用场景

- 在手机或平板浏览器上使用本机 Codex 会话
- 给局域网内的团队成员提供带密码认证的 Codex 入口
- 用 diff 审阅面板检查并撤销/重放 Codex 的文件更改

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L17: Codex WebUI connects directly to `codex app-server --stdio` and exposes the local Codex experience through a respon
> L23: - Real `codex app-server --stdio` bridge over WebSocket

## 星数曲线

```mermaid
xychart-beta
    title "lezi-fun/codex-webui 星数(近 14 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 45 --> 62
    line [46, 47, 48, 49, 50, 52, 53, 54, 55, 56, 57, 58, 60, 61]
```

2026-11-21 46 → 2026-12-20 61（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `eae0ae00222e` · [字段定义](../../DATASET.md)*
