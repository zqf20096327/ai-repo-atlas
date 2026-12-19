# gemron/Termexo

⭐ 128 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/gemron/Termexo) · [官网](https://www.termexo.com/) · 个人维护 · 中文 README

**本地终端工作台：为多个编码 Agent 提供终端管理与手机重连**

基于 Tauri 2 与 Angular 构建的本地优先终端工作台，为 Claude Code、Codex CLI、OpenCode、Pi Agent、Grok Build、Antigravity、Kimi Code CLI、Amp CLI 八个编码 Agent 各分配一个项目终端，支持会话恢复、跨 Agent 任务交接、浮动状态提示、MCP 本地控制（让一个 AI 操作另一个 Agent 的终端）、通过自建 relay 或局域网/VPN 从手机重连，另有配套的 Fleet 多机任务路由应用。MIT 许可，不包含模型订阅，需自行安装各 Agent CLI 与模型访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 八个编码 Agent 的并列终端管理与原生会话恢复
- MCP 本地服务器：用自然语言让 AI 列出/操作工作区与终端
- termexo-relay 手机远程重连，会话帧 AES-256-GCM 加密
- Termexo Fleet 按任务难度在多机节点间路由任务

## 适用场景

- 同时运行多个编码 Agent 分工实现、测试与审查
- 离开电脑后从手机查看进度并回复批准请求
- 在多个项目间用工作区组织终端、布局与配置
- 多台机器之间按模型与账户分配任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L25: Let Claude Code implement a change while Codex reviews the diff beside it. Termexo gives each agent a terminal in y
> L85: ## Let one AI operate another: start in three steps
> L89: 1. Open **Settings → AI control (MCP)**. Enable the local server, keep automatic connection checked, and allow term

## 星数曲线

```mermaid
xychart-beta
    title "gemron/Termexo 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19"]
    y-axis "stars" 49 --> 135
    line [56, 58, 59, 61, 116, 123, 124, 125, 127, 128, 127, 128, 128]
```

2026-11-20 56 → 2026-12-19 128（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `dc6db359c4a6` · [字段定义](../../DATASET.md)*
