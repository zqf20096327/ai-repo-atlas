# guuguo/remodeck

⭐ 26 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/guuguo/remodeck) · [官网](https://hub.guuguo.top/agent-control) · 个人维护 · 中文 README

**给 AI 编程 Agent 用户的多开桌面控制台与手机远程面板**

RemoDeck 是一个自托管的轻量桌面控制台（macOS/Linux/Windows，Node.js 22+ 运行），只读解析本机 Codex、Claude Code、Antigravity、Grok、Qoder、ZCode 等编程 Agent 的会话记录，按项目聚合多开会话；支持中途切换 Agent 接力续跑、跨引擎共享记忆与树状任务拆解、多账号额度识别。通过 Cloudflare 隧道、Tailscale Funnel 或自托管 Docker 中继实现手机扫码远程监控、查看 Diff、批复权限与排队派发指令，配一次性配对码与 HttpOnly Cookie 鉴权。可选 Three.js 3D 工位看板与语音总控视图。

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

- 一个轻量客户端多开接管 Codex/Claude Code/Antigravity/Grok/Qoder/ZCode 会话
- 任务中途切换 Agent 接力续跑，配多账号额度自动识别
- 跨引擎自动共享记忆与树状任务拆解追踪
- 手机扫码远程监控输出、代码 Diff、批复权限与排队指令（Cloudflare/Tailscale/自托管中继）

## 适用场景

- 同时跑多个编程 Agent 会话时不想多开重型 IDE 和终端
- 某个模型额度用尽时切换到另一个 Agent 继续当前任务
- 离开电脑后用手机查看 Agent 进度、批准权限或排队下一条指令
- 用 3D 看板查看各 Agent 工位状态

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  用一个超省内存的轻量桌面端，取代一堆重型 AI 客户端 （原 Agent Control）
> L21: > - **严格只读解析上游记录**：只读解析 `~/.codex`、`~/.claude`、`~/.gemini`，自定义标题、置顶与归档保存在 RemoDeck（Agent Control）独立数据目录，**绝不修改**上游工
> L63: 不用同时开着三四个 Electron IDE 和一堆终端吃光内存。RemoDeck 用一个轻量原生客户端（macOS / Linux / Windows）接管 **Codex、Claude Code、Antigravity、Gro

## 星数曲线

```mermaid
xychart-beta
    title "guuguo/remodeck 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 10 --> 27
    line [11, 16, 17, 18, 19, 20, 21, 22, 23, 26, 26]
```

2026-11-25 11 → 2026-12-24 26（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6bc8bd4d55f3` · [字段定义](../../DATASET.md)*
