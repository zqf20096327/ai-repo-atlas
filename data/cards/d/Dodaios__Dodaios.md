# Dodaios/Dodaios

⭐ 488 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/Dodaios/Dodaios) · [官网](https://dodaios.ai) · 个人维护

**本地开源桌面助手：统一调度多个编码 agent 并验证其产出**

Dodaios 是本地安装的开源桌面应用（含无头服务器模式），将用户已有的编码 agent CLI、模型订阅与 API key 集中在一个本地工作区：语音唤醒/听写或文字下达目标，内置 Agentic IDE 中最多并行 4 条编码线程（Git worktree 隔离），对每个 agent 产出的 diff 做独立核查（扫描删测试/静默 lint、检查 CI），并以文档/幻灯片节点、内置浏览器、48 个插件与 MCP 服务器扩展到编码之外。自我改进循环由不可编辑的 judge kernel 评估，不训练或微调模型。数据以文件形式留在本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 启动各编码 agent 的官方 CLI，用户自行登录，无厂商锁定与加价
- 独立核查编码 agent 的 diff：删/跳测试、静默 lint、CI 状态，返回裁定
- 自我改进由固定 judge kernel 依历史 PR/记忆任务度量决定，可 Stop/Take back/Lock
- 支持 wake word 与听写本地运行（无需 API key）

## 适用场景

- 同时并行多个编码任务而不用逐个盯终端
- 避免手动在不同 AI 工具间复制粘贴上下文
- 对 agent 产出的代码改动做自动化核查后再合并
- 把周报、幻灯片等编码后续工作交给同一助手完成

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L53: Dodaios is a locally installed, open-source desktop app (and headless server) for Windows, macOS and Linux. Instead
> L65: Out of the box it works with **10 coding agents** (Claude Code, Codex, Cursor CLI, OpenCode, Kimi Code, GLM Coding 
> L69: Real work doesn't stop at a pull request — you still need release slides, a spreadsheet, a browser check or a statu

## 星数曲线

```mermaid
xychart-beta
    title "Dodaios/Dodaios 星数(近 26 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13"]
    y-axis "stars" 349 --> 500
    line [361, 365, 371, 377, 386, 389, 404, 421, 437, 445, 449, 453, 455, 459, 460, 462, 465, 469, 473, 475, 477, 480, 482, 483, 485, 488]
```

2026-11-11 361 → 2026-12-13 488（+127）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `880f19ace300` · [字段定义](../../DATASET.md)*
