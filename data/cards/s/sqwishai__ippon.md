# sqwishai/ippon

⭐ 152 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/sqwishai/ippon) · [官网](https://sqwish.ai/blog/ippon) · 组织维护

**Mac 本地决策模型运行时，为 agent 提供低延迟判定**

面向 Apple silicon Mac 的本地决策模型推理运行时：以命令行、Python 库（Decider）与本地 HTTP 服务三种方式对文本/图像/音频/视频执行分类、评分与概率判定，每个请求可含多个问题，并缓存重复答案。每个模型构建与创作者自身代码的概率做公差校验（ippon verify/eval），帮助用户确认阈值可用。内置自研 Kettei Core/Dot 模型，支持在 console.sqwish.ai 微调。以 curl 安装脚本、pip 与源码（需 cargo）分发，Apache-2.0 许可。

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

- 文本/图像/音频/视频多模态判定，单次请求可带多问题并返回概率
- 每个模型构建对照创作者代码做概率公差校验（ippon verify / ippon eval）
- 本地 HTTP 服务兼容多种决策 API（/v1/decide、System One、/v1/decisions、llama.cpp /models）
- 默认答案缓存与跨 agent 共享单模型服务

## 适用场景

- 在本地 Mac 上对客户消息做退款/分级/紧急度判定并接入 agent 工作流
- 为 Claude Code、Codex、Cursor 等 agent 添加可复用的决策模型工具
- 对自己标注的样本做模型评测并确定判定阈值

## 场景标签

`推理引擎` `多模态` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L35: Set up ippon on this Mac, the runtime for local decision models at
> L132: To share one model with every app and agent on your Mac, serve it. In a terminal, `ippon serve kettei-core` prints
> L226: - llama.cpp's model list at `GET /models`, so Pi's built-in llama.cpp provider finds ippon's models, and its `/lla

## 星数曲线

```mermaid
xychart-beta
    title "sqwishai/ippon 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18"]
    y-axis "stars" 50 --> 161
    line [59, 60, 63, 64, 68, 71, 73, 119, 140, 148, 150, 152, 152]
```

2026-11-28 59 → 2026-12-18 152（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `50e8b26a2920` · [字段定义](../../DATASET.md)*
