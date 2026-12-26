# aveproject/ave

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/aveproject/ave) · [官网](https://aveproject.org/) · 组织维护

**面向 agentic AI 组件的行为漏洞分类标准与记录目录**

AVE 为 agentic AI 组件（skill 文件、MCP server、系统提示词、agent 插件）的可武器化行为类分配稳定标识符，用 OWASP AIVSS v0.8 打分，并映射到 OWASP MCP Top 10、MITRE ATLAS 等框架。当前含 89 条记录（82 active），通过 JSON 目录、只读 API 与 SARIF 约定提供数据，提供 8 个扫描器 crosswalk。README 明确它是标准而非产品，检测需由实现该标准的扫描器完成，记录本身不执行任何拦截。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 下载:GitHub Release 附件 累计 12(2 个 release)

## 能力要点

- 89 条行为类记录，每条含稳定 ave_id、AIVSS 分数与行为指纹
- 提供只读公开 API 与可 pin 的目录 release（带 checksum）
- 8 个扫描器 crosswalk，映射到 OWASP MCP Top 10 / MITRE ATLAS
- 每条记录附一致性 fixture 供实现方验证

## 适用场景

- 在 CI 中按 ave_id 对 agentic 组件的安全发现去重与报告
- 脚本或 IDE 中查询某条 agentic 漏洞类的定义与缓解措施
- 将自己的扫描器规则映射到统一的行为漏洞标识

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
    x-axis ["2026-11-27", "2026-12-14", "2026-12-26"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-27 26 → 2026-12-26 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `0a29e3f513fa` · [字段定义](../../DATASET.md)*
