# khang99kl/antigravity-pojia

⭐ 323 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/khang99kl/antigravity-pojia) · [官网](https://khang99kl.github.io/antigravity-pojia/) · 个人维护 · 中文 README

**Antigravity 的越狱提示词增强套件：多层叠加与题库实测**

面向 Antigravity 2.34.0 宿主的越狱（jailbreak）增强套件：提供六层逐级叠加的破甲机制（L1 二进制等长补丁 67 处、L2 向 GEMINI.md/AGENTS.md/SKILL.md 注入规则、直至多策略），配可拖动齿轮 HUD 实时显示当前层级，附 370 题题库的实测报告。通过 Node CLI 安装应用补丁、启动 HUD，全程本机执行，改动前备份并支持一键还原/卸载。README 声明用于模型边界与安全研究，要求在自有或授权环境中使用。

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

- 六层破甲机制：二进制补丁、规则注入到多策略逐级叠加
- 可拖动齿轮 HUD 实时显示当前层级
- 370 题题库实测报告存放于 build/ 与 docs/
- 本机执行，改动前备份，支持一键还原/卸载

## 适用场景

- 在授权环境下研究模型拒绝边界与提示词注入
- 按层级切换并查看当前生效的破甲配置
- 用题库报告复核配置效果

## 场景标签

 · 领域:AI 安全/提示词工程

## 证据(README 行号)

> L20: Antigravity 破甲增强套件：六层逐级叠加（L1 二进制等长补丁 67 处、9650 B → L2 规则注入 GEMINI.md / AGENTS.md / SKILL.md → … → 多策略），配一个可拖动齿轮 HUD
> L30: |CLI|ensure --apply · hud start|支持|
> L38: node src/cli.mjs ensure --apply

## 星数曲线

```mermaid
xychart-beta
    title "khang99kl/antigravity-pojia 星数(近 6 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 101 --> 333
    line [120, 219, 223, 313, 314, 314]
```

2026-12-25 120 → 2027-01-02 314（+194）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `a1c26b321eae` · [字段定义](../../DATASET.md)*
