# XiaomiMiMo/MiMo-Code

⭐ 13,802 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/XiaomiMiMo/MiMo-Code) · [官网](https://mimo.xiaomi.com/mimocode) · 组织维护 · 中文 README

**终端内运行的 AI 编码代理 CLI，可读写代码、执行命令、管理 Git**

MiMoCode 是小米开源的终端原生 AI 编码助手：提供 build/plan 等多个 agent 模式、持久化记忆（SQLite FTS5 检索）、上下文检查点重建、子代理并行与 /goal 停止条件判定。内置 deep-research、fact-check、research-experiment 三个 JavaScript 编排工作流，技能系统按名称与 BM25 相关性自动加载。安装后首次启动引导配置，支持 OAuth 登录、API key 接入与任意 OpenAI 兼容 API。默认终端不兼容 macOS Terminal.app。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 2,18 位贡献者
- 涨星:近 1 天 **+10**(自 20261016 起算)
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP

## 能力要点

- build/plan agent 模式与子代理并行、后台执行与取消
- SQLite FTS5 跨会话持久记忆与基于检查点的上下文重建
- 三个内置确定性工作流：deep-research / fact-check / research-experiment
- 技能系统支持 BM25 检索与 /<skill-name> 调用，默认内置技能关闭

## 适用场景

- 在终端里让 agent 读写代码、运行命令并管理 Git
- 长期项目中跨会话保留架构决策与任务进度
- 运行多代理并行的研究报告或事实核查工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: MiMoCode is a terminal-native AI coding assistant. It can read and write code, run commands, manage Git, and use a 
> L13: MiMoCode supports connecting to any mainstream LLM provider API.

## 星数曲线

```mermaid
xychart-beta
    title "XiaomiMiMo/MiMo-Code 星数(近 24 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 13794 --> 13819
    line [13798, 13796, 13798, 13799, 13803, 13804, 13807, 13809, 13807, 13809, 13810, 13811, 13813, 13812, 13814, 13813, 13814, 13817, 13815, 13811, 13803, 13801, 13799, 13799]
```

2026-11-28 13,798 → 2026-12-27 13,799（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2543bd49786d` · [字段定义](../../DATASET.md)*
