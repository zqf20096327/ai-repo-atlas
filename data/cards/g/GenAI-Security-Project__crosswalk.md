# GenAI-Security-Project/crosswalk

⭐ 40 · JavaScript · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/GenAI-Security-Project/crosswalk) · [官网](https://genai-security-project.github.io/crosswalk/) · 组织维护

**面向安全合规人员：OWASP GenAI 风险到 26 个行业框架控制项的映射库**

将 4 份 OWASP GenAI 风险清单（LLM Top 10、Agentic Top 10、DSGAI、Agentic Skills）中的 51 个漏洞逐条映射到 EU AI Act、NIST、ISO、SOC 2 等 26 个行业框架的控制项，产出 77 个映射文件、26 份合规报告与 166 条事件记录。提供纯浏览器运行的 Web 应用（打分/浏览/搜索）、Node 脚本（差距评估、OSCAL/STIX 导出）与 npm 包供编程查询。许可证为 CC BY-SA 4.0，隶属 OWASP Lab；多数映射条目状态为 unreviewed。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 51 个 OWASP GenAI 漏洞 × 26 个框架的控制项映射，77 个 Markdown 映射文件
- Web 应用纯浏览器运行，无需安装与登录，可生成覆盖度评分卡
- Node 脚本支持 OSCAL（GRC 平台）与 STIX 2.1（SIEM/SOAR）格式导出
- 可将候选风险与映射控制项写入 CycloneDX 格式的 AIBOM

## 适用场景

- CISO 选定已实施的框架后导出差距报告
- 安全工程师按风险检索所有对应控制项
- GRC/审计人员将合规报告导入 ServiceNow/Archer
- ML 工程师在模型 AIBOM 中附上候选风险与控制项

## 场景标签

 · 领域:安全/合规治理

## 证据(README 行号)

> L8:  Which controls from framework X address GenAI risk Y?
> L9:  Every OWASP GenAI risk, mapped control by control to the frameworks you already have to satisfy.
> L48: **This repo solves that.** Every OWASP GenAI vulnerability
> L207: ## What this repository provides

## 星数曲线

```mermaid
xychart-beta
    title "GenAI-Security-Project/crosswalk 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-25", "2026-12-04", "2026-12-07"]
    y-axis "stars" 32 --> 41
    line [33, 36, 37, 38, 39, 40, 40]
```

2026-11-07 33 → 2026-12-07 40（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `2715098d515c` · [字段定义](../../DATASET.md)*
