# Ike-li/claude-chat-mobile

⭐ 59 · JavaScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Ike-li/claude-chat-mobile) · [官网](https://ccm.osolee.cc.cd/) · 个人维护 · 中文 README

**手机自托管网页端，远程驱动本机 Claude Code CLI**

自托管的移动 Web 聊天界面：通过 Agent SDK 驱动本机 claude CLI，使手机可查看、续接和新建终端里的会话，复用同一份 CLAUDE.md、MCP、skills 与登录配置。手机端提供工具审批卡、AskUserQuestion 选项点选、锁屏推送、斜杠命令、文件浏览、/rewind 回退、用量额度查看等。服务、会话记录、设备信任与审计保存在本机，局域网可独立运行，无需注册账号；公网访问经 Cloudflare Tunnel 或 Tailscale 等隧道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 经 Agent SDK 驱动本机 claude CLI，沿用既有 CLAUDE.md/MCP/skills/权限规则
- 工具审批、提问应答、任务完成推送至锁屏
- 已连接文件夹内全部历史会话可见可续，含 /rewind 与会话分叉
- 单用户自托管，AUTH_TOKEN 鉴权 + 新设备审批机制

## 适用场景

- 出门时用手机接着在电脑上跑的 Claude Code 会话
- 手机上审批工具调用、回答 agent 提问
- 使用第三方网关或 API key 且希望记录保存在本机的场景

## 场景标签

`编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L32: * **手机上驱动的就是你电脑上那个 claude。** 通过 Agent SDK 驱动本机的 `claude` CLI，同一份 CLAUDE.md、MCP、skills、登录和权限规则。目标是终端里能做的事，手机上都能做。
> L107: 手机 PWA / 浏览器 ↕ Socket.io ↕ CCM Server（本机） ↕ Claude Agent SDK ↕ 本机 claude CLI
> L110: 手机提供**远程操作界面**。真正执行代码、读项目、调工具、维护会话的仍然是你电脑上的 Claude Code——没有数据库、没有多租户、没有 SaaS 后端。

## 星数曲线

```mermaid
xychart-beta
    title "Ike-li/claude-chat-mobile 星数(近 9 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 55 --> 60
    line [56, 57, 58, 57, 58, 57, 58, 59, 59]
```

2026-11-29 56 → 2026-12-28 59（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `699b0e7ea99d` · [字段定义](../../DATASET.md)*
