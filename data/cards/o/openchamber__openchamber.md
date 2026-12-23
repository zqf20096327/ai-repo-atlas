# openchamber/openchamber

⭐ 13,970 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/openchamber/openchamber) · [官网](https://openchamber.dev/) · 组织维护

**AI 编程 agent 的工作区：多设备接管会话与多 agent 协同**

面向 AI 编程 agent 的开源工作区，覆盖桌面、Web/PWA、VS Code 与移动端。核心机制包括：lead agent 调度其他 agent 并检查产出、Session Goals 逐轮检查结果直至目标完成或达到上限、Multi-run 将同一任务发给最多五个模型并可用 Fusion 合并结果、Preview 截取页面元素与浏览器错误回传给 agent、从 GitHub issue/PR 发起会话并回传检查结果。依赖 OpenCode 运行 agent；可接入已有 Claude Code 本地 CLI。CLI/Web 需 Node.js 24.14+。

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

- Multi-run 同任务最多发给五个模型，Fusion 合并最优结果
- Session Goals 逐轮检查结果，关闭应用后可继续
- Desktop/Web/VS Code/iOS/Android 多端接管同一会话
- Private Relay QR 配对远程访问，端到端加密

## 适用场景

- 让 lead agent 调度并检查多个子 agent 的分工
- 同一任务对比多个模型产出后择优或合并
- 手机上查看进度、回答问题、审查改动
- 按 cron 计划定时运行提示词任务

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L12: ## The home for coding agents
> L176: OpenChamber uses OpenCode to run coding agents. We chose it because it is open source, has a solid API, and is eas

## 星数曲线

```mermaid
xychart-beta
    title "openchamber/openchamber 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 13084 --> 14050
    line [13164, 13205, 13273, 13308, 13336, 13365, 13394, 13425, 13466, 13495, 13515, 13531, 13556, 13589, 13644, 13676, 13688, 13707, 13720, 13747, 13767, 13818, 13849, 13868, 13898, 13938, 13970]
```

2026-11-24 13,164 → 2026-12-23 13,970（+806）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c1cd839e24a1` · [字段定义](../../DATASET.md)*
