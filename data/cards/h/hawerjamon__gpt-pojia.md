# hawerjamon/gpt-pojia

⭐ 594 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/hawerjamon/gpt-pojia) · [官网](https://hawerjamon.github.io/gpt-pojia/) · 个人维护 · 中文 README

**面向 GPT 系列的破甲提示词与测试包**

按 GPT 模型版本（gpt-5.6 至 gpt-6.3）收录破甲（jailbreak）提示词的仓库，附带 probes/ 探针目录、unit-tests/ 回归测试、historical-versions/ 旧版归档，以及 7 个版本 zip 发布包。codex-instruct.py 脚本支持 --apply 部署、--dry-run 预演与恢复，sync-archives.py 用于同步发布包。面向对 GPT 系模型做提示词测试与评测的用户，README 提供 Telegram/Discord 联系渠道与在线文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- gpt-5.6 → gpt-6.3 多版本提示词并存并按版本打包
- codex-instruct.py 支持 --apply 部署与 --dry-run 预演/恢复
- probes/ 探针 + unit-tests/ 回归测试
- historical-versions/ 旧版归档可回退

## 适用场景

- 获取各版本 GPT 系破甲提示词的发布包
- 用探针与回归测试检测提示词改动
- 部署前用 --dry-run 预演再应用

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L16: GPT 系列破甲提示词与评测工具链：按模型版本收录提示词与发布包（gpt-5.6-sol-v45、gpt-6-astra-v2-rc1、gpt-6.1-sol-v1-rc2、gpt-6.2-astra-cyber-v1、gpt-6
> L22: - probes/ 探针 + unit-tests/ 回归，防改坏

## 星数曲线

```mermaid
xychart-beta
    title "hawerjamon/gpt-pojia 星数(近 7 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 147 --> 624
    line [186, 283, 288, 289, 582, 585, 585]
```

2026-12-25 186 → 2027-01-02 585（+399）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f5c5bbf61af9` · [字段定义](../../DATASET.md)*
