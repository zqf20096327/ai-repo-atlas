# yoza10635/dsh-argp

⭐ 20 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/yoza10635/dsh-argp) · 个人维护 · 中文 README

**dsh 长会话的上下文压缩插件：剪枝+可召回**

DeepSeek Harness（dsh）的上下文压缩插件，面向跑工具密集长会话的用户。机制：工具结果按实体标签做 0 LLM 确定性剪枝，原文留存 append-only 日志并可按标签/关键词逐字召回；对话正文只在压缩事务内做 LLM 摘要；发请求前按占用率触发线先压后发，超窗 400 拒收后自动压缩重试。提供 /argp 状态卡与 /compact 手动压缩。以 npm 包分发，经 dsh plugin 命令安装；宿主需在兼容版本范围内，minimal preset 需额外配置。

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

- 工具结果按实体标签确定性剪枝，0 LLM、可复算
- 被剪原文留存 append-only 日志，按标签/关键词逐字召回
- 正文散文摘要与主对话共享前缀，只在压缩事务内触发
- 发送前压缩与 400 超窗拒收兜底两条触发通路

## 适用场景

- 跑大量读文件、跑命令、搜索的工具密集长会话时控制上下文
- 长会话中找回已被压缩掉的历史原文
- 控制 LLM 会话的 token 成本与缓存命中率

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: **长会话吃满上下文窗口，LLM 摘要式压缩又贵、又慢、又打碎前缀缓存——而且忘掉的找不回来。** 本插件是 DeepSeek Harness（dsh）的上下文压缩插件，换了个压缩方向：只把「过时、被取代、不属于当前焦点轮」的工具
> L20: dsh plugin --profile <name> add dsh-argp
> L125: - **剪枝（0 LLM）**：工具结果按实体身份贴标签（`document:<path>` / `command:<family>` / `errorcode:<CODE>` / `scope:<dir>`，另有 `tool:

## 星数曲线

```mermaid
xychart-beta
    title "yoza10635/dsh-argp 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-16", "2026-12-25", "2026-12-28", "2026-12-30"]
    y-axis "stars" 16 --> 22
    line [17, 18, 20, 21, 20, 20]
```

2026-12-01 17 → 2026-12-30 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `b2fcb7ec1720` · [字段定义](../../DATASET.md)*
