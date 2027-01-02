# aels/redcat

⭐ 436 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/aels/redcat) · 个人维护

**给 AI Agent 用的假设驱动渗透测试技能库与流程插件**

面向已获授权的安全测试场景，把渗透测试组织为假设—证据—裁决的流程：一次性授权门锁定范围，攻击状态机含回退边，append-only 案件账本记录假设与证据，最终报告须通过机器校验（观察+复现+影响三证齐全）。路由脚本按任务文本选取 15 个技术路由之一，仅读取对应技能文件以节省上下文；内置从 112 个上游仓库策展的 1687 个技能，覆盖侦察、Web、AD、云、逆向、C2 等全链条。以 Claude Code 插件及通用 Agent Skills 目录形式分发，需 Python 3.9+ 与 git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1687 个去重技能库，来自 112 个上游仓库并逐一打分排序
- 确定性技能路由：按任务文本只加载对应 technique 文件
- 机器门禁：范围未锁定禁止行动，证据链不完整禁止出报告
- 多平台安装：Claude Code 插件、Hermes、Gemini CLI、OpenCode 及通用 skills 目录

## 适用场景

- 在授权范围/众测项目里让 AI Agent 按方法学执行渗透测试
- 为支持 Agent Skills 标准的 CLI agent 接入安全技能库
- 要求测试过程留痕、每条结论有可复现证据链的红队工作

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: **A hypothesis-driven red-team plugin (pentest harness) for AI agents. For authorized security testing only.**
> L16: - **Bookkeeping - deterministic routing and gates.** A router script picks the right technique file from your task 

## 星数曲线

```mermaid
xychart-beta
    title "aels/redcat 星数(近 10 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 352 --> 443
    line [359, 370, 377, 383, 396, 401, 421, 429, 436, 436]
```

2026-12-23 359 → 2027-01-02 436（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `10b71a21f52b` · [字段定义](../../DATASET.md)*
