# duzhenxun/pop-agent

⭐ 168 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/duzhenxun/pop-agent) · [官网](https://pop.xs25.cn/) · 个人维护 · 中文 README

**给本地编码 Agent 提供网页工作台的 UI，可旁观推理并中途插话**

PopAgent 是一个面向已安装编码 Agent 引擎的本地 Web 前端：左侧会话列表、中间流式展示思考块、工具调用、改动文件与 token/成本，用户可在回合中途插话纠正；会话直接读取引擎自身的 JSONL/线程文件，无数据库、无账号。支持 pi、Codex、Claude Code、OpenCode、DeepSeek Harness 等引擎，各自走原生循环；提供多引擎交叉审校、回合级 fork/跨引擎切换、12 种画布视图、免费中继远程访问、会话分享、语音、定时任务、桌面控制与手机推送。macOS 提供 .dmg，命令行经 npm 全局安装。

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

- 流式展示思考块/工具调用/成本，并支持回合中途插话
- 多引擎并行只读审校与 PK（@codex @claude 等）
- 回合级 fork、cherry-pick 与跨引擎交接
- 免费公共中继实现无公网 IP 的远程 HTTPS 访问

## 适用场景

- 在网页里实时旁观编码 Agent 的推理与文件改动并随时纠正
- 让两个引擎对同一问题并行作答并比对结论
- 在手机上远程查看和操控本机 Agent 会话
- 把 Agent 会话以链接或离线 HTML 分享给他人

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: **What it is**: a front end that lays an agent's *process* open — thinking blocks, tool calls, changed files, token
> L122: |**pi** (default)|native SDK|full plugin / skill ecosystem, lazy tool loading, approval gate, subagents, **native 

## 星数曲线

```mermaid
xychart-beta
    title "duzhenxun/pop-agent 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18"]
    y-axis "stars" 150 --> 169
    line [151, 158, 163, 164, 165, 166, 167, 168, 168]
```

2026-11-28 151 → 2026-12-18 168（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `860a7b452dc4` · [字段定义](../../DATASET.md)*
