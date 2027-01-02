# aveproject/ave

⭐ 27 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/aveproject/ave) · [官网](https://aveproject.org/) · 组织维护

**面向安全团队的 agentic AI 行为漏洞分类标准与记录目录**

AVE 是 agentic AI 组件的行为分类标准（非产品）：为 skill 文件、MCP server、系统提示词等可被武器化的行为类别分配稳定 ID，按 OWASP AIVSS v0.8 规范打分，并映射到 OWASP MCP Top 10、MITRE ATLAS 等框架。记录经提案、撰写、CI 校验、发布四阶段维护，当前含 89 条记录（82 active）；提供只读公开 API、可下载的全量 JSON 目录与可固定的版本发布；另含 8 个到第三方扫描器的 crosswalk。它不做运行时拦截，需独立的策略/门禁层消费其记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 下载:GitHub Release 附件 累计 12(2 个 release)

## 能力要点

- 89 条行为漏洞记录，含 AIVSS v0.8 评分与行为指纹
- 映射 OWASP MCP Top 10 / MITRE ATLAS / NIST AI RMF
- 只读公开 API 与可 pin 的目录发布（checksum/attest）
- 8 个扫描器 crosswalk 及 SARIF 输出约定

## 适用场景

- CI 中按固定目录版本对 skill/MCP 组件做安全门禁
- 跨不同扫描器统一漏洞命名并去重
- 查询某条 agent 行为漏洞类的评分与缓解措施

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **The open behavioral classification standard for agentic AI components.**
> L45: AVE is a standard, not a product. The `bawbel-scanner` implements it as the
> L51: AVE is a naming and classification standard. It assigns stable IDs to

## 星数曲线

```mermaid
xychart-beta
    title "aveproject/ave 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-14", "2027-01-02"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-12-04 26 → 2027-01-02 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `ea055061aa44` · [字段定义](../../DATASET.md)*
