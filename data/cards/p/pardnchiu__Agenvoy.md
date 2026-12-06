# pardnchiu/Agenvoy

⭐ 688 · Go · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/pardnchiu/Agenvoy) · [官网](https://agenvoy.com/) · 个人维护 · 中文 README

**本地常驻 AI agent 运行器：一句话生成工具并供多 agent 共用**

以单个 Go 二进制运行的本地 agent harness，作为守护进程 24/7 常驻，数据与凭据保存在本机。核心机制：无合适工具时自动调用无密钥公共 API 或编写脚本工具并在沙箱测试后注册；内置 MCP server 与 client，使 Claude Code、Codex 等 agent 共享同一工具库；支持 cron 调度、三层记忆、语音交互与 Telegram/Discord 外联。命令经 macOS sandbox-exec 或 Linux bubblewrap 沙箱执行，网络默认关闭。当前处于 review-and-cleanup 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自动生成脚本工具并在沙箱测试后注册复用
- 内置 MCP server/client，工具库供 Claude Code、Codex 等 agent 共享
- 一句话创建 cron/一次性调度任务并推送结果
- 十一家模型服务商单接口接入，支持订阅 OAuth 登录

## 适用场景

- 让 agent 查询实时数据并在无工具时自动生成工具
- 把每日股票/报告类重复工作变成定时自动化任务
- 对本地文件做搜索问答（RAG）
- 通过 MCP 让多个 agent 复用同一套沙箱工具

## 场景标签

`RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Say what you need in one sentence; it builds the tool, sandbox-tests it, and shares it with Claude Code, Codex and 
> L206: OpenClaw, Hermes Agent, DeepSeek Harness and pi are TypeScript or Python projects; Agenvoy's core is a single Go b
> L212: |Multi-model dispatch|Eleven providers behind one interface plus any OpenAI-compatible endpoint; each task is rout

## 星数曲线

```mermaid
xychart-beta
    title "pardnchiu/Agenvoy 星数(近 26 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 494 --> 717
    line [512, 570, 580, 586, 594, 599, 603, 604, 608, 615, 618, 621, 624, 628, 634, 642, 662, 671, 679, 690, 693, 697, 695, 699, 684, 688]
```

2026-11-06 512 → 2026-12-06 688（+176）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `d59caf7430b5` · [字段定义](../../DATASET.md)*
