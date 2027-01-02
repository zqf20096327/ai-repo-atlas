# trailhq/Trail-Code

⭐ 11,925 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/trailhq/Trail-Code) · [官网](https://trailhq.com/trail-code) · 组织维护

**为 Claude Code/Codex 多会话提供统一决策收件箱与共享会话**

以 npm 包形式安装的命令行工具，嵌入 Claude Code 或 Codex 内运行：`/inbox` 列出所有等待人工决策的会话（问题、权限、计划、评审），在统一界面作答后对应会话继续执行。支持将某个会话以链接方式共享给队友，对方在浏览器中观看并可提问，权限分建议/完全访问两级。`--full` 模式将历史决策写入仓库内 .md 笔记，Agent 提问前先查规则与笔记避免重复询问；不可逆操作通过 hook 强制等待人工批准。需 Claude Code 2.1.337+ 与 Node 20.16+/22.3+，无独立应用与账号，遥测可关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /inbox 汇总多会话待决问题并就地作答
- 浏览器共享会话，权限分级（suggest/full access）与密钥过滤
- 决策沉淀为仓库内笔记，Agent 提问前自动检索
- 不可逆操作由 hook 强制人工批准，含 trail sent/telemetry 等数据流审计命令

## 适用场景

- 同时运行多个编码 Agent 会话时统一处理它们的提问与权限请求
- 需要队友协助决策时分享实时会话而无需对方安装工具
- 团队把重复出现的决策写成笔记供 Agent 自动引用

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Trail-code is a decision inbox for Claude Code and Codex. Type `/inbox` to see which sessions are waiting on you and
> L70: It lives inside Claude Code or Codex, so there's no new app, no account and no API key. For Codex, use `trail init 

## 星数曲线

```mermaid
xychart-beta
    title "trailhq/Trail-Code 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11553 --> 11955
    line [11586, 11626, 11644, 11669, 11684, 11745, 11760, 11771, 11780, 11786, 11799, 11804, 11822, 11836, 11840, 11850, 11858, 11864, 11868, 11876, 11883, 11886, 11890, 11897, 11902, 11922, 11922]
```

2026-12-04 11,586 → 2027-01-02 11,922（+336）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a6ed8c0c88fe` · [字段定义](../../DATASET.md)*
