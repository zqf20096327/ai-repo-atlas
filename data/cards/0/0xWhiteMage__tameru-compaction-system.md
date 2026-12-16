# 0xWhiteMage/tameru-compaction-system

⭐ 10 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/0xWhiteMage/tameru-compaction-system) · [官网](https://github.com/0xWhiteMage/hermes-tameru-plugin) · 个人维护

**为长时运行 AI agent 压缩工具输出上下文的 Python 引擎**

Tameru 提供确定性的、查询感知的上下文压缩：将日志、diff、测试输出等大块工具输出压缩为与任务相关的摘录，保留错误信息，并在输入歧义或节省不足时回退返回原文；支持可选的原文恢复指针与逐次调用诊断收据。零 LLM 调用，仅依赖 Python 标准库，提供 Python API、CLI（tameru-compress）与针对 Hermes Agent、DeepSeek Harness 的插件（各插件仓库独立分发引擎副本）。限制：默认策略为抽取式而非摘要式，摘要路径需自行配置端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零 LLM 调用与零第三方依赖，典型日志约 5ms 处理
- fail-open 设计：歧义/畸形/低节省输入返回原文
- 可选恢复存储：摘录可指回原文，凭据不写入恢复库
- 约 30 种格式适配（日志、diff、kubectl、JSON/CSV、SARIF 等）

## 适用场景

- 压缩 agent 会话中 600 行级别的构建日志以减少上下文占用
- 在保留报错证据的前提下精简测试/CI 输出
- 为自定义 agent harness 编写上下文压缩插件

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: **Deterministic, query-aware context compaction for long-running AI agents. Local, fail-open, with recoverable orig
> L123: The engine is harness-agnostic. Each plugin lives in its own repository and vendors this engine unchanged — plugin

## 星数曲线

```mermaid
xychart-beta
    title "0xWhiteMage/tameru-compaction-system 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-16"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2026-12-16 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `a797cfbe6085` · [字段定义](../../DATASET.md)*
