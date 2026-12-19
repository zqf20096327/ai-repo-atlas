# HikaruEgashira/parsentry

⭐ 49 · Rust · AGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/HikaruEgashira/parsentry) · [官网](https://hikaruegashira.github.io/parsentry/) · 个人维护

**AI agent 驱动的安全扫描器：以形式化属性核验安全承诺**

Parsentry 将安全承诺转化为可检查的属性，对代码与系统进行扫描并输出发现结果；支持在 --model 目录中以 JSON Pointer 检查项核验运维事实（facts.json 快照，含 equals/max_age 等规则与 SHA-256 记录）。接入方式为向编码 agent 粘贴 SKILL.md 指令以在本机安装并常驻运行，自动探索扫描候选。提供可选独立 collector 将认证快照存入 R2/S3。许可证为 AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 承诺转化为属性（promises become properties）的核验机制
- 基于 JSON Pointer 的事实检查：equals/max_age/SHA-256 记录
- 向编码 agent 粘贴 SKILL.md 即可安装并常驻本机扫描
- 可选 collector 将认证快照存储至 R2/S3

## 适用场景

- 对本机代码库执行自动化安全扫描并报告发现
- 以属性检查核验隐私政策等合规承诺是否落实
- 用快照证据（含时效限制）复核运维控制项

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **Recursively Self-improving Security for "Governance at Scale"**
> L13: Open your coding agent and paste:
> L39: Use the actual observation time (UTC Unix seconds, integer), not the rescan time. Omit unknown observations or use 

## 星数曲线

```mermaid
xychart-beta
    title "HikaruEgashira/parsentry 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-19"]
    y-axis "stars" 47 --> 50
    line [48, 49, 49]
```

2026-11-20 48 → 2026-12-19 49（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `66d85626c708` · [字段定义](../../DATASET.md)*
