# yoza10635/dsh-argp

⭐ 20 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/yoza10635/dsh-argp) · 个人维护 · 中文 README

**dsh 宿主的上下文压缩插件：剪枝工具结果、遗忘可撤销**

作为 DeepSeek Harness（dsh）的插件安装，处理 agent 长会话的上下文占用：按实体标签对工具结果做确定性剪枝（0 LLM），原文保留在 append-only 日志并可通过 recall_history/search_history 逐字取回；对话正文只在压缩事务内做 LLM 摘要，请求超出窗口上限时先压缩再发送。提供 /argp 状态卡与 /compact 手动压缩命令，README 给出实测对照表、336 run 质量基准，并列出已知限制（压缩后首请求全量重载、附件不可释放等）。面向跑工具密集长会话的 agent 用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工具结果按实体标签确定性剪枝（0 LLM，同输入同输出、可复算）
- 被剪原文留 append-only 日志，按标签或关键词逐字取回
- 对话正文只在压缩事务内做 LLM 摘要，与前缀逐字节共享
- provider 超窗拒收后自动压缩并重发的兜底通路

## 适用场景

- 跑工具密集的 agent 长会话，控制上下文成本
- 需要被压缩掉的历史原文随时可找回
- 请求频繁撞上下文窗口上限的场景

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: **长会话吃满上下文窗口，LLM 摘要式压缩又贵、又慢、又打碎前缀缓存——而且忘掉的找不回来。** 本插件是 DeepSeek Harness（dsh）的上下文压缩插件，换了个压缩方向：只把「过时、被取代、不属于当前焦点轮」的工具
> L20: dsh plugin --profile <name> add dsh-argp
> L136: - **正文散文摘要**需要一条 compaction 用途的 LLM 路由，缺省自动跟随宿主 `agent.options`；路由不可用时摘要自动关闭、零网络、保原文。摘要质量随模型指令遵循能力缩放，失败方向永远是「少压」。

## 星数曲线

```mermaid
xychart-beta
    title "yoza10635/dsh-argp 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-16", "2026-12-24"]
    y-axis "stars" 15 --> 21
    line [16, 17, 18, 20, 20]
```

2026-11-25 16 → 2026-12-24 20（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4b68168220e1` · [字段定义](../../DATASET.md)*
