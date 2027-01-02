# newnol/awesome-openwebui-stack

⭐ 17 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/newnol/awesome-openwebui-stack) · [官网](https://newnol.github.io/awesome-openwebui-stack/#/) · 组织维护

**按使用目标检索 Open WebUI 工具与参考栈的社区目录**

面向 Open WebUI 用户的社区策展目录：按目标（找论文、生成 Office 文档、总结视频、本地模型等）索引 tools、functions、pipes、stacks 与 integrations，每条列出前置要求、兼容性限制、安全说明与证据链接。目录数据存于 catalog.json，由 JSON Schema 与自动化测试校验，站点为纯静态页面，无需登录即可浏览。明确声明仅收录有实现证据的条目，且文档化不等于经过测试或背书，与 Open WebUI 官方无隶属关系。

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

- 按使用目标组织的条目索引（工具/函数/管道/栈/集成）
- catalog.json 数据配合 JSON Schema 与 node --test 自动化校验
- 静态站点浏览，无登录、无埋点、无 API token 要求
- 双语页面（英语/越南语）与明暗主题

## 适用场景

- 为 Open WebUI 挑选实现某目标的扩展前先查前置要求与安全说明
- 按证据链接核对条目实现后再自行按上游项目安装
- 查看自托管多服务参考栈的组织方式

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L9: Find Open WebUI tools, functions, pipes, integrations and reference stacks **by what you want to do**. Compare prere
> L50: Listing data lives in `data/catalog.json`. A JSON Schema and automated checks protect the format. The explorer read
> L70: This is a curated community directory, not an app store, security certification or tutorial for writing extensions.

## 星数曲线

```mermaid
xychart-beta
    title "newnol/awesome-openwebui-stack 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-04 17 → 2027-01-02 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `03bfd03f4c53` · [字段定义](../../DATASET.md)*
