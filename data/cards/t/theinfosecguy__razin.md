# theinfosecguy/razin

⭐ 17 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/theinfosecguy/razin) · [官网](https://theinfosecguy.github.io/razin/) · 个人维护

**对 SKILL.md agent 技能做静态安全扫描的本地 CLI**

Razin 是一个本地运行的静态分析扫描器，读取 SKILL.md 格式定义的 LLM agent 技能，不执行技能代码，输出确定性的安全发现结果；提供可选的沙箱工件流程，封存经审批的计划并模拟验证。安装方式为 Homebrew tap 或 PyPI，CLI 支持 scan 与 validate-config 命令，可按高严重级别设置 CI 门禁失败，输出 JSON/CSV/SARIF 报告。要求 Python 3.12+，文档另有独立站点。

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

- 仅静态分析不执行技能代码，输出确定性发现
- JSON/CSV/SARIF 多格式报告导出
- --fail-on 门禁支持 CI 集成
- 可选沙箱工件流程：封存审批计划并模拟验证

## 适用场景

- 在 CI 流水线中对 agent 技能做安全门禁扫描
- 安装第三方 SKILL.md 技能前本地审查其安全风险
- 团队内统一技能安全检查配置并校验

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L1: Razin - Static analysis for LLM agent skills
> L5: Razin is a local scanner for `SKILL.md`-defined agent skills.
> L6: It performs static analysis only (no execution) and writes deterministic findings.

## 星数曲线

```mermaid
xychart-beta
    title "theinfosecguy/razin 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-29"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-11-30 16 → 2026-12-29 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d64abfa7979c` · [字段定义](../../DATASET.md)*
