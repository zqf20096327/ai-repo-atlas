# come1314/windows-disk-cleanup

⭐ 3 · PowerShell · MIT · 推送 2026-11-02 · [GitHub](https://github.com/come1314/windows-disk-cleanup) · 个人维护 · 中文 README

**给 AI Agent 的 Windows C 盘清理技能：白名单+逐项确认**

一个 PowerShell 脚本形式的磁盘清理工具，既可作为 WorkBuddy/AI Agent skill 安装，也可单独当普通脚本运行。核心机制是五层安全设计：目录白名单、硬编码黑名单（WinSxS、System32、.vhdx 等绝不触碰）、子树校验、无 -Confirm 时仅试运行、jsonl 审计日志。提供 scan/report/clean/verify 等模式，其中 verify 用于清理后对账，解释释放空间与删除量不一致的原因。起因是作者一次删除 AI 编程助手备份文件导致空间对不上的真实事故。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五层安全设计：白名单、黑名单、子树校验、试运行、审计日志
- 83 项 selftest 安全断言，含真实删除路径验证
- verify 模式做清理后对账与泄漏排查
- 支持中文/英文报告（-Lang），脚本本身纯 ASCII

## 适用场景

- AI 助手帮忙清 C 盘前，逐项确认才执行删除
- 清理后解释为什么释放的空间和删除体积对不上
- 保护 Docker WSL 的 .vhdx 等容易被误当缓存的文件

## 场景标签

 · 领域:系统工具/磁盘清理

## 证据(README 行号)

> L3: > 一个给 Windows 清理磁盘空间的 WorkBuddy / AI Agent skill，核心特征是**删之前必须你点头，且只能删登记过的东西**。
> L76: ### 不装 skill，只当普通脚本用

## 星数曲线

```mermaid
xychart-beta
    title "come1314/windows-disk-cleanup 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `fe688a0cd03d` · [字段定义](../../DATASET.md)*
