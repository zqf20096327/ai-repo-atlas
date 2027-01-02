# rinke-zk/muse-doctor

⭐ 45 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/rinke-zk/muse-doctor) · 个人维护 · 中文 README

**为 AI agent 工作区做安全与结构体检的扫描工具**

面向 Muse/AI 智能体工作区的静态检查工具：一条命令扫描 AGENTS.md、SOUL.md、MEMORY.md 与 SKILL.md 文件，检查泄露密钥、危险指令、提示注入短语、技能结构问题、上下文文件过大与失效链接，输出四项 0–100 分评分及带规则 ID、严重程度与修复建议的清单；安全 error 直接评级 F。支持 --json/--md 报告、CI 门禁退出码策略、忽略清单与阈值配置，可仓内 git clone 后直接以 Python 运行，零第三方依赖。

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

- 检查泄露密钥、危险指令与技能内提示注入短语，报告中密钥始终掩码
- 安全/结构/上下文/链接四项评分，安全 error 直接封顶为 F
- --json/--md 报告与 --fail-on 退出码策略可用于 CI 门禁
- 附 Muse 技能文件与可用的 AGENTS.md/SOUL.md 模板

## 适用场景

- 分享或提交 agent 工作区前排查泄露的密钥与危险指令
- 清理膨胀的上下文文件以减少每轮会话的 token 消耗
- 在 CI 中对 agent 工作区做门禁检查

## 场景标签

 · 领域:开发工具/安全审计

## 证据(README 行号)

> L14: **muse-doctor** scans it all in one command and gives you a graded fix list —
> L44: |🔐 **Security 安全**|Leaked secrets (API keys, GitHub tokens, AWS keys, private keys — always masked in reports), dan
> L68: - `--json` — machine-readable report for CI / 机器可读报告，适合 CI

## 星数曲线

```mermaid
xychart-beta
    title "rinke-zk/muse-doctor 星数(近 10 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 47
    line [5, 10, 13, 15, 16, 22, 34, 37, 44, 44]
```

2026-12-21 5 → 2027-01-02 44（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ce75905961ea` · [字段定义](../../DATASET.md)*
