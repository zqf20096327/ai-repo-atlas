# yuxinlaile/McD-saver

⭐ 134 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/yuxinlaile/McD-saver) · [官网](https://yuxinlaile.github.io/McD-saver/demo.html) · 个人维护 · 中文 README

**给麦当劳用户在点单前用券组合优化省钱的 Agent Skill**

以麦当劳中国官方 MCP Server 为数据源的省钱检查工具，提供三种形态：遵循 SKILL.md 开放标准的 Agent Skill（装进 WorkBuddy/Claude Code/Cursor/Codex）、直连官方 MCP 的独立 CLI（scripts/mcd.py）、纯前端免登录在线试算页。核心机制为四步省钱检查（领券→选券→双价对比→积分评估）、确定性枚举的券组合优化器、美团/抖音团购手动录入的全渠道比价、临期券用券排程。运行仅依赖 Python 3.9+ 标准库；官方 MCP 限中国大陆个人非商业用途，用户确认前不创建订单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 官方 calculate-price 实测无券/带券双价，优惠金额不虚构
- 券组合优化器支持预算/热量/蛋白/钠四维约束
- 美团/抖音团购券手动录入与官方价同口径比价
- 临期券扫描与多单用券排程时间轴

## 适用场景

- 点麦当劳前跑一遍省钱检查，挑出最优用券方案
- 把囤着的团购券和官方券放一起算哪个更划算
- 健身控卡人群在预算和营养约束下规划点单
- 管理临期券，避免券过期浪费

## 场景标签

 · 领域:生活消费/决策辅助

## 证据(README 行号)

> L31: - **Agent Skill**：一份 `SKILL.md` 遵循开放标准，装进 WorkBuddy / Claude Code / Cursor / Codex 即用；
> L55: **💰 省钱四步检查**（核心方法论，Agent 自动执行）
> L60: **🧮 券组合优化器**（`optimizer.py`）

## 星数曲线

```mermaid
xychart-beta
    title "yuxinlaile/McD-saver 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 133 --> 135
    line [134, 134]
```

2026-12-02 134 → 2027-01-01 134（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `829aab46836b` · [字段定义](../../DATASET.md)*
