# duzhenxun/pop-agent

⭐ 167 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/duzhenxun/pop-agent) · [官网](https://pop.xs25.cn/) · 个人维护 · 中文 README

**给已装编码 Agent 引擎加本地 Web UI，实时看推理并可中途插话**

PopAgent 是本地运行的 Web 前端，读取已安装编码 Agent 引擎（pi、Codex、DeepSeek Harness、opencode、Claude Code）的会话文件并展示思考块、工具调用、改动文件与 token 成本，支持回合中插话纠正。三条规则：无数据库（会话保持引擎自身 JSONL 文件）、引擎缺失能力在 UI 隐藏、默认仅监听 127.0.0.1，远程访问需显式 -H 0.0.0.0 且先设密码。另含语音输入/TTS、cron 定时任务、macOS 无障碍树驱动的电脑控制、任务画布、Web Push 与手机 PWA。安装方式为 macOS .dmg 或 npm 全局安装。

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

- 接入五个引擎各自的官方循环，按能力矩阵隐藏不可用按钮
- 会话不建数据库，直接读写引擎自身 JSONL/threads 文件
- 语音输入默认离线（macOS SFSpeechRecognizer），TTS 可换 edge/kokoro/qwen3
- 定时任务、电脑控制、画布、Web Push、远程访问同一进程内实现

## 适用场景

- 在浏览器里查看并中途纠正编码 Agent 的执行过程
- 手机上通过远程访问继续查看和操作本地 Agent 会话
- 给定时任务（如每天早上检查仓库）配置无人值守运行

## 场景标签

`编码 Agent` `语音合成` · 领域:编码与开发

## 证据(README 行号)

> L21: **What it isn't**: not another agent engine, and not a SaaS that moves your sessions to the cloud. It doesn't rewri
> L96: |Engine|How it's wired|Notes|

## 星数曲线

```mermaid
xychart-beta
    title "duzhenxun/pop-agent 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 150 --> 167
    line [151, 158, 163, 164, 165, 166, 166]
```

2026-11-28 151 → 2026-12-08 166（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `2dc9bdcac8f2` · [字段定义](../../DATASET.md)*
