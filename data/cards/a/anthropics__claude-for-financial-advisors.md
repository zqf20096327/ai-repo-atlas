# anthropics/claude-for-financial-advisors

⭐ 197 · HTML · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/anthropics/claude-for-financial-advisors) · 组织维护

**给财务顾问的 Claude Cowork 插件：8 个可运行工作流**

Anthropic 提供的 Claude Cowork 插件，以 Markdown/JSON 形式的 skills 组织 8 个财务顾问工作流：客户会前准备、会后 CRM 笔记、SEC 营销规则合规预检、潜在客户资料整理、组合再平衡审查、另类投资简报、遗产税务简报与首次运行设置。通过第三方连接器拉取 Addepar、Schwab、Wealthbox 等系统的实时数据，未连接时可回退为粘贴/上传；所有写入外部系统的操作需顾问逐项批准。插件本身不保存客户数据；声明为参考实现，不再积极维护，不接收贡献。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个 skills 覆盖会前/会后/合规/再平衡/遗产税务等顾问工作流
- 经第三方连接器读取 Addepar、BlackRock、Schwab 等系统的实时数据
- 所有写入外部系统的操作需顾问显式批准
- 作为 Claude 插件市场插件一键安装

## 适用场景

- 客户会议前生成审查准备文档与议程
- 把会议记录转为 CRM 笔记和行动项
- 对客户材料做 SEC 营销规则合规预检
- 生成税收感知的组合再平衡计划草案

## 场景标签

`工作流自动化` `金融量化` · 领域:效率与自动化

## 证据(README 行号)

> L3: A plugin from Anthropic that gives financial advisors a set of ready-to-run workflows for Claude Cowork that draw li
> L5: The plugin is a set of skills written as plain instructions (Markdown and JSON). It holds no client data: when an ad

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/claude-for-financial-advisors 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 105 --> 205
    line [113, 146, 148, 149, 150, 151, 153, 154, 155, 157, 160, 163, 164, 166, 172, 175, 179, 182, 184, 188, 190, 191, 193, 197]
```

2026-11-07 113 → 2026-12-07 197（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `012317e03dc8` · [字段定义](../../DATASET.md)*
