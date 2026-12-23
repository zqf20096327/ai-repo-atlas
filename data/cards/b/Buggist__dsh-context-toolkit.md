# Buggist/dsh-context-toolkit

⭐ 19 · JavaScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Buggist/dsh-context-toolkit) · 个人维护 · 中文 README

**DSH 插件组合包：让 agent 自主管理上下文水位与折叠**

面向 DSH 平台的两个插件打包：context_usage 让 agent 实时看到上下文占用与三段水位（按模型自动定档），compact_context 让 agent 在任务闭环点自主决定折叠旧历史，折叠前写记忆笔记、原文分层存档至 ~/.dsh/context-spill/（raw jsonl + 可 grep 骨架 + 层目录），压缩后唤醒并验证投递。刻意不自动压缩、不提供检索工具接口、不动 DSH 会话日志、压不动子 agent 会话。通过 tgz 拖拽或 PowerShell 脚本安装，需重启 DSH 生效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 自主选择压缩时机，在任务闭环点折叠而非到线强制打断
- 折叠原文分层留档：raw jsonl + 骨架 md + 层目录，可回查不丢失
- 按模型 id 自动识别档位的三段水位线，认不出的模型走 medium 保守档
- 记录并回补外部折叠（/compact、DSH 到线自动压缩），raw 自动 gzip 瘦身

## 适用场景

- 用 DSH 做长任务时降低 token 成本并避免上下文退化
- 需要在压缩后回查被折叠掉的原文细节
- 按所用模型精调上下文报警阈值

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: 这个插件的做法是：**让它自己看得见还剩多少余地，然后在一个段落做完的时候自己动手整理。**
> L26: |`dsh-tool-compact`|`compact_context`|agent 自主压缩：选段 → 折叠 → 叠区原文存档（raw + 骨架誊本 + 层目录）→ 压缩前写记忆 → 压缩后唤醒并验证投递|
> L141: |`context_usage` 报「窗口未知，三段水位不可用」|`llm.resolveModelInfo` 没给出 `contextWindow`（模型未声明，或 provider 没暴露）|在 `tool-usage` 的

## 星数曲线

```mermaid
xychart-beta
    title "Buggist/dsh-context-toolkit 星数(近 10 点)"
    x-axis ["2026-12-06", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2 --> 20
    line [3, 4, 5, 9, 16, 18, 17, 18, 19, 19]
```

2026-12-06 3 → 2026-12-23 19（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7aa161bc7c2b` · [字段定义](../../DATASET.md)*
