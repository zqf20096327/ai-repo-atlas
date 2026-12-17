# gemron/Termexo

⭐ 128 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/gemron/Termexo) · [官网](https://www.termexo.com/) · 组织维护

**本地优先的编码 Agent 终端工作台，支持手机远程接管**

基于 Tauri 2 与 Angular 22 构建的本地终端工作台，为 Claude Code、Codex CLI、OpenCode、Pi Agent、Grok Build、Antigravity、Kimi Code CLI、Amp CLI 等八个编码 Agent 各提供一个终端，支持会话恢复、跨 Agent 任务交接、浮动 HUD 提示待处理终端、通过自建 relay 或局域网/VPN 从手机重连续发指令，并可经本地 MCP 让一个 AI 操作另一个 Agent。不含模型订阅，需自行安装 Agent CLI 并配置模型访问。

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

- 同时管理多个编码 Agent 终端并支持会话搜索与恢复
- 本地 MCP 服务器让 AI 用自然语言列出/操作工作台终端与任务
- 通过自托管 relay、可信局域网或 VPN 从手机重连终端，AES-256-GCM 加密
- Termexo Fleet 伴侣应用按任务难度在多机节点间分配任务

## 适用场景

- 让 Claude Code 写代码同时用 Codex 审查 diff
- 长任务离开电脑后用手机查看进度并回复审批
- 在多个 Agent 间交接任务上下文继续工作
- 在多台机器间路由分配编码任务并跟踪成本

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A local terminal workbench for your coding agents.
> L25: Let Claude Code implement a change while Codex reviews the diff beside it. Termexo gives each agent a terminal in y
> L87: MCP connects AI to Termexo. **Ask in everyday language; no tool names or code required.** Install and sign in to th

## 星数曲线

```mermaid
xychart-beta
    title "gemron/Termexo 星数(近 14 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 48 --> 135
    line [55, 56, 58, 59, 61, 116, 123, 124, 125, 127, 128, 127, 128, 128]
```

2026-11-18 55 → 2026-12-17 128（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6876144bbf8c` · [字段定义](../../DATASET.md)*
