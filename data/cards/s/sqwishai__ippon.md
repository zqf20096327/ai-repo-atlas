# sqwishai/ippon

⭐ 63 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/sqwishai/ippon) · 组织维护

**在 Mac 上本地运行决策模型的推理运行时**

面向 Apple silicon Mac 的决策模型（分类/判定类，输出概率而非生成文本）本地推理运行时：通过 CLI、Python 库和本地 HTTP 服务提交文本、图片、音频、视频请求，返回 yes/no 概率、选项分布或量表分数；支持多问题单次读取、对话缓存、答案缓存与多客户端共享同一模型。每个模型构建对照创作者代码做容差校验，并提供 ippon verify/eval 在本机复验与打分。仅支持 macOS on Apple silicon，需 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模态决策请求：文本最低 51 ms，音频/图片/视频均可读取
- 本地 HTTP 服务与 MCP 服务器，多个 agent 共享一个模型
- 每个构建对照创作者代码的概率容差校验（ippon verify）
- q8 量化选项与答案缓存（默认开启，可关闭）

## 适用场景

- 客服工单的意图/退款/紧急度本地批量判定
- 给 Claude Code 等 coding agent 挂本地决策模型做 issue 分类
- 在自己的 Python 进程内嵌决策模型推理

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L1: ippon, run decision models on your mac
> L12: **Run decision models on your Mac, blazing fast,** down to **51 ms** text (14 ms on cached context), **39 ms** audi
> L124: To share one model with every app and agent on your Mac, serve it. In a terminal, `ippon serve kettei-core` prints

## 星数曲线

```mermaid
xychart-beta
    title "sqwishai/ippon 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 58 --> 64
    line [59, 60, 63]
```

2026-11-28 59 → 2026-11-30 63（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `fdd9494855c1` · [字段定义](../../DATASET.md)*
