# Mt-Youya/dsh-plugins

⭐ 203 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Mt-Youya/dsh-plugins) · [官网](https://npmjs.com/package/@cyrusdoyle/dsh-plugins) · 个人维护

**DSH 的会话洞察插件包：拆解 AI 会话每轮真实上下文构成**

面向 DeepSeek Harness（DSH）宿主的插件集合，核心是 Sessions Insight 面板：解析 Claude Code、DSH、Codex、Cursor、Pi、Antigravity、VS Code 系及 Cline·Roo 的本地会话日志，展示每轮喂给模型的上下文构成（系统提示、工具定义、记忆、历史、工具结果、图片）及用量是精确 usage 还是字符估算。只读日志不回写，删除会话需确认；余额与版本检查默认关闭，出站仅限两个固定 HTTPS 端点。要求 DSH 0.2.1-rc.5+。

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

- 解析 8 类 AI 编码工具的会话日志，输出上下文构成与成本
- 区分精确 usage 与字符折算的估算值
- 只读设计：不回写源日志，删除会话需确认
- 通过 handoff 路由在 DSH 会话间传递简报

## 适用场景

- 查看每次 AI 编码会话实际消耗的上下文与费用
- 排查上下文压缩与工具定义占用
- 在多个 AI 工具的会话日志间统一查看

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: A plugin collection for DeepSeek Harness (DSH). Install this one bundle to get every plugin listed below; each plugi
> L14: |Sessions Insight|`@cyrusdoyle/dsh-sessions-insight`|Opens up what each turn of a Claude Code, DSH, Codex, Cursor, 
> L18: Requires DSH 0.2.1-rc.5 or newer (see `docs/adr/0002-asar-021-is-the-contract.md`). First decide which profile to i

## 星数曲线

```mermaid
xychart-beta
    title "Mt-Youya/dsh-plugins 星数(近 22 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 100 --> 212
    line [109, 132, 137, 147, 152, 157, 162, 167, 170, 175, 179, 183, 191, 195, 199, 175, 179, 183, 187, 199, 203, 203]
```

2026-12-03 109 → 2027-01-02 203（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `26dd4780d46e` · [字段定义](../../DATASET.md)*
