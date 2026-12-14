# he-yufeng/CoreCoder

⭐ 1,995 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/he-yufeng/CoreCoder) · [官网](https://pypi.org/project/corecoder/) · 个人维护 · 中文 README

**千行级可读的 AI 编程 agent 参考实现，供学习与 fork**

用约 2,000 行引擎、4,272 行纯 Python 实现的最小编程 agent：while 循环加八个工具（bash、文件读写编辑、glob、grep、todo、子 agent），支持读写文件、执行 shell、三级上下文压缩、token/费用统计与本地花费上限，所有会改动磁盘的操作先征求用户同意。通过 OpenAI 兼容 API 接入模型，两个环境变量即可切换 provider，另有 LiteLLM 可选后端。定位是可通读、可打断点改动的活教材，README 附 8 篇双语源码解读文章。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 1,968 行引擎纯 Python 实现，全部代码可一个下午读完
- 八个工具实现读文件、改代码、跑测试、汇报的完整 agent 循环
- 三级上下文压缩（50%/70%/90% 阈值）与可配置 fallback 模型链
- 本地花费上限 CORECODER_MAX_COST_USD 与 reasoning 流式展示

## 适用场景

- 想理解 coding agent 内部原理的开发者通读源码
- 在其基础上 fork 出自己的编程 agent
- 用自有 API key 在终端跑一个最小编码助手

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L33: I've always felt coding agents get talked about as if they were arcane. Strip a tool like Claude Code or Cursor all
> L60: Give it a model and a key and it goes. It speaks the OpenAI-compatible API by default, and switching providers is u
> L95: Eight tools: `bash`, `read_file`, `write_file`, `edit_file`, `glob`, `grep`, `todo_write` (a task checklist the age

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/CoreCoder 星数(近 23 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 1912 --> 2001
    line [1919, 1920, 1924, 1928, 1931, 1937, 1944, 1955, 1973, 1978, 1981, 1982, 1985, 1989, 1988, 1987, 1988, 1989, 1990, 1993, 1994, 1993, 1993]
```

2026-11-15 1,919 → 2026-12-14 1,993（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `e52a75347ce0` · [字段定义](../../DATASET.md)*
