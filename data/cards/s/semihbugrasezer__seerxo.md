# semihbugrasezer/seerxo

⭐ 31 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/semihbugrasezer/seerxo) · [官网](https://www.seerxo.com) · 个人维护

**Etsy 卖家的 AI 标题/描述/标签生成 CLI 与 MCP 服务器**

面向 Etsy 卖家的文案工具：输入一次产品描述，生成标题（含备选）、纯文本描述、13 个标签及属性与关键词建议；也提供对已有 listing 打分并给出修改项的分析（免费）、批量处理 products.txt/CSV 逐条计费。分发形式包括 npm 全局安装的 CLI、托管 MCP 服务器（Claude/ChatGPT 连接器接入）、Claude Code 插件与 Claude Code skill。生成走按月的 credit 额度（免费 5 条/月，付费至 300 条/月），不读取或修改用户的 Etsy 店铺。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次输入生成标题、描述、13 个标签、属性与关键词建议
- 托管 MCP 服务器（api.seerxo.com/mcp）+ 本地 Claude Desktop 两种接入方式
- CLI 提供 analyze（免费打分）、batch（批量 CSV）、--json 脚本输出
- Claude Code 插件与 skill 可补充材料/尺寸等缺失信息后再消耗 credit

## 适用场景

- 为手工产品批量生成 Etsy listing 文案
- 分析现有 listing 哪些字段薄弱并改写
- 在 Claude/ChatGPT 对话中直接要一份 listing

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: **Describe your product once. Get an Etsy title, a description and 13 tags, ready to paste.**
> L75: Seerxo runs a hosted MCP server for Etsy listings, so there is nothing to install:

## 星数曲线

```mermaid
xychart-beta
    title "semihbugrasezer/seerxo 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-02"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-12-28 31 → 2027-01-02 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `847a6eb5ca5e` · [字段定义](../../DATASET.md)*
