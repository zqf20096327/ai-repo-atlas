# XXm222/ecommerce-batch-listing

⭐ 46 · TypeScript · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/XXm222/ecommerce-batch-listing) · 个人维护 · 中文 README

**电商商家批量保存商品草稿的桌面工具，含 MCP 接入**

Electron 桌面应用，支持拼多多、淘宝/天猫、抖店三平台：从 Excel 导入或采集本店在售商品，在本机 SQLite 资料库核对图片、规格、价格与库存后，按店铺批量保存草稿，正式发布仍由商家后台确认。内置 MCP 通道提供 15 个工具（读取模板、查看商品、保存草稿、查询任务），供外部 AI 客户端接入操作。公开版遵循 PolyForm Noncommercial 1.0.0，多店并发、AI 生图等功能属商业版 Pro，需书面授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持拼多多、淘宝/天猫、抖店的批量草稿保存，各平台类目覆盖范围在 README 列明
- MCP 通道 15 个工具（get_template_spec/list_products/save_to_draft/get_tasks 等），可被 MCP 客户端调用
- 本机 SQLite 资料库，同平台同类目商品资料可跨店铺复用
- 提供 Windows x64 与 macOS Apple 芯片安装包，附 SHA-256 校验值

## 适用场景

- 把 Excel 商品资料批量导入并按店铺保存草稿
- 采集自己在售商品，导出资料给同事或其他店铺复用
- 通过 MCP 客户端让 AI 助手自动整理资料并保存草稿

## 场景标签

 · 领域:电商运营工具

## 证据(README 行号)

> L9: **电商批量上架助手**支持拼多多、淘宝 / 天猫和抖店。导入 Excel 或采集自家在售商品，在本机核对图片、规格、价格和库存，再按店铺批量保存草稿。**正式发布由你在商家后台确认。**
> L78:  通过 MCP 接入 AI 助手
> L33: |MCP 接入|15 个工具，覆盖采集、整理与草稿|23 个工具，支持生图、审图和入库|

## 星数曲线

```mermaid
xychart-beta
    title "XXm222/ecommerce-batch-listing 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 41 --> 46
    line [42, 44, 45]
```

2026-12-16 42 → 2026-12-19 45（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5a9f4e55a182` · [字段定义](../../DATASET.md)*
