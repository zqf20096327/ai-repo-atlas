# chenlaoer288/dsh-intent-tree

⭐ 4 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/chenlaoer288/dsh-intent-tree) · 个人维护 · 中文 README

**DSH 长会话意图树与压缩保真度审计插件**

面向 DeepSeek Harness（dsh）的旁路插件，读取 dsh-session 不可变事件流，把 50~200 轮长会话解析为主/支线结构化概括树，并在压缩点嵌入关卡节点展示压缩摘要原文；点击「审计压缩」由旁路模型比对原始用户要求与摘要，输出保真度评分、遗漏硬约束与偏差警告，遗漏项可一键召回回当前对话。默认仅本地 TF-IDF 预解析（0 Token），提炼/审计独立选模型与推理强度，不改动主会话配置。依赖已安装的 DSH 环境，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 dsh-session 事件流中的 compaction/summary 事件并嵌入压缩点关卡节点
- 旁路模型逐条比对压缩摘要与原始要求，产出保真度评分与遗漏项召回
- 本地 TF-IDF 主题质心 + 意图识别预解析，0 Token 秒出图
- 可拖动透明悬浮窗、跨屏浮窗与一键 Quote 引用释放

## 适用场景

- 长周期 AI 协作开发中回溯每轮任务、完成度与未决项
- 检查多次上下文压缩后哪些硬性约束被摘要遗漏
- 区分主线开发与支线检索/排错，复盘会话结构

## 场景标签

`Agent 记忆` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L5: **DeepSeek Harness 长会话原意进程树 & 上下文压缩保真度审计插件**
> L25: **`dsh-intent-tree`** 不让你重新爬几百屏聊天记录，也不强迫你回退时间点重聊——它作为**独立旁路插件**，把整场会话提炼成一棵**高密度结构化概括树**：看清每轮「我下发的任务 / 做了什么 / 完成度 / 
> L51:  * 纯 Node.js ESM + 原生 React，零第三方 npm 依赖；只读会话日志，所有缓存与报错日志原子存放在 `$DSH_HOME/data/dsh-intent-tree/`，HTTP 路由复用 DSH 原生连接鉴

## 星数曲线

```mermaid
xychart-beta
    title "chenlaoer288/dsh-intent-tree 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 6
    line [5, 4, 4]
```

2026-12-05 5 → 2026-12-26 4（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e052feb9464f` · [字段定义](../../DATASET.md)*
