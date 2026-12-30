# yyu0310/cc-to-grok-bridge

⭐ 12 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/yyu0310/cc-to-grok-bridge) · 个人维护

**把 Claude Code 的规则/技能/hooks 桥接复用到 Grok Build**

一套桥接脚本：将 Claude Code 工作区配置迁移到 Grok Build——系统提示指向同一 CLAUDE.md、复用 ~/.claude/commands 技能、经 hook_adapter.py 把现有 CC 安全脚本翻译成 Grok 的 deny 协议实现硬拦截，另有 memory_sync 的单向内存拉取与可选推送。附 ccgrok.sh 研究助手包装器，以只读标志运行 grok -p。要求 macOS/Linux、Python 3.10+，且需已装好 Claude Code 与 Grok Build CLI；脚本本身不复制任何密钥。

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

- hook 适配器翻译 payload 字段与 deny 协议，实现工具调用硬拦截
- 复用 CLAUDE.md 与 ~/.claude/commands 技能（含符号链接）
- CC→Grok 内存拉取 + 三区隔离 + rules 指针，可选受限推送
- ccgrok.sh 以只读标志驱动 grok -p 做干净目录的研究查询

## 适用场景

- 把已有的 Claude Code hooks 安全策略原样套用到 Grok Build
- 在 Grok 会话中复用 Claude Code 的技能与项目规则
- 用只读包装器跑带来源标注的纯研究查询

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Bridge **Claude Code** → **Grok Build**: reuse rules / skills, run the same hook hard-gates via an adapter, optional
> L13: |Hooks|Call your existing Claude Code security scripts through a thin adapter that translates allow/deny for Grok (
> L58: So you cannot point Grok straight at CC scripts. A thin **adapter** (`scripts/hook_adapter.py`) sits in the middle:

## 星数曲线

```mermaid
xychart-beta
    title "yyu0310/cc-to-grok-bridge 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-01 12 → 2026-12-30 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6037fafb3d96` · [字段定义](../../DATASET.md)*
