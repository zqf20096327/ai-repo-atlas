# shaneconner/fold

⭐ 20 · JavaScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/shaneconner/fold) · [官网](https://shaneconner.com/projects/pi-fold/) · 个人维护

**Pi 编码代理的无损上下文折叠扩展**

pi-fold 是 Pi 编码代理的扩展包：当上下文窗口接近阈值时，将最旧的已完结内容替换为简报（brief），原文保存在磁盘上可随时 peek/expand 找回；重写按批次提交，使前缀缓存保持命中，README 自报的基准测试中输入约 95% 来自缓存。提供自动折叠、折叠条可视化、4 个斜杠命令与一个 agent 工具。需 Node 22+ 与 Pi 0.83+，采用 MITNC-1.0 许可，可与 pi-canon 记忆库配合使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 无损折叠：简报链接到带哈希校验的原始消息，支持 peek 与 expand
- 批量提交 marks，一次重写保持前缀缓存命中
- 提供 /fold-status、/fold、/fold-editor、/fold-settings 四个命令
- agent 工具 pi_fold_context 提供 status/peek/expand/refold/pin 等动作

## 适用场景

- 长会话编码任务中保持上下文窗口可管理
- 需要在压缩后仍能找回早期对话原文的场景
- 降低长会话中前缀缓存重复读取带来的成本

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Lossless context folding for Pi.** pi-fold rotates stale context out of the window and into short briefs, while th
> L58: The agent gets one tool, `pi_fold_context`, with actions to `status`, `peek`, `expand`, `refold`, `pin` and `unpin`

## 星数曲线

```mermaid
xychart-beta
    title "shaneconner/fold 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-25"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-26 19 → 2026-12-25 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `80dd9b6f2378` · [字段定义](../../DATASET.md)*
