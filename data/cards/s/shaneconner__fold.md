# shaneconner/fold

⭐ 20 · JavaScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/shaneconner/fold) · [官网](https://shaneconner.com/projects/pi-fold/) · 个人维护

**Pi 编码 agent 的无损上下文折叠扩展**

面向 Pi 编码 agent 的上下文管理扩展：把窗口中陈旧片段替换为摘要式 brief，原文保留在磁盘可随时 peek 或 expand 恢复，与丢弃原文的 compaction 方式不同。折叠自动进行并批量提交重写，使 provider 前缀缓存保持命中，README 引用在一个 curl 代码库 64 阶段任务上的对比测试。安装依赖 Node 22+ 与 Pi 0.83+，通过 pi install 安装，MIT 许可。作者声明目前不在日常使用中，issue 与 PR 按时间回应。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 折叠后原文保留在磁盘，可 peek/expand 恢复，hash 校验
- marks 批量提交的缓存友好节奏，测试中约 95% 输入来自缓存
- 提供 /fold-status、/fold-settings 等命令与 pi_fold_context agent 工具
- 与 Pi 自带 compaction 并存，作为先于触发的机制

## 适用场景

- 长会话编码任务中控制上下文窗口占用与 token 成本
- 折叠旧上下文后仍需回溯早期对话细节的场景
- 配合长期记忆存储（如 pi-canon）管理 agent 会话

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Lossless context folding for Pi.** pi-fold rotates stale context out of the window and into short briefs, while th
> L58: The agent gets one tool, `pi_fold_context`, with actions to `status`, `peek`, `expand`, `refold`, `pin` and `unpin`

## 星数曲线

```mermaid
xychart-beta
    title "shaneconner/fold 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-24"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-25 19 → 2026-12-24 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e6b0558ce9db` · [字段定义](../../DATASET.md)*
