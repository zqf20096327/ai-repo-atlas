# XXm222/ecommerce-batch-listing

⭐ 47 · TypeScript · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/XXm222/ecommerce-batch-listing) · 个人维护 · 中文 README

**给电商商家批量整理商品资料并按店保存上架草稿的桌面工具**

基于 Electron 的桌面应用，支持拼多多、淘宝/天猫、抖店三平台：从 Excel 模板导入或采集自家在售商品（1–50 件），在本机核对图片、规格、价格和库存后按店铺批量保存草稿，正式发布仍需商家后台确认。内置 MCP 通道（公开版 15 个工具），外部 AI Agent 可通过 get_template_spec、list_products、save_to_draft 等工具读取模板、查看商品并保存草稿。公开版遵循 PolyForm Noncommercial 许可，多店并发、AI 生图等功能在商业版 Pro 中提供。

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

- 支持拼多多、淘宝/天猫、抖店的草稿批量保存与 Excel 模板导入
- MCP 通道提供 15 个工具，供外部 AI Agent 采集、整理与保存草稿
- 同平台同类目商品资料可跨店铺复用，无需重新导入
- Windows x64 与 macOS Apple 芯片安装包，macOS 已签名并公证

## 适用场景

- 整理一次商品资料后向多家店铺批量上架草稿
- 采集自家在售商品复用图片和规格
- 通过 MCP 让 AI Agent 自动整理商品并保存草稿

## 场景标签

 · 领域:电商运营工具

## 证据(README 行号)

> L9: **电商批量上架助手**支持拼多多、淘宝 / 天猫和抖店。导入 Excel 或采集自家在售商品，在本机核对图片、规格、价格和库存，再按店铺批量保存草稿。**正式发布由你在商家后台确认。**
> L78:  通过 MCP 接入 AI 助手
> L86: 公开版可用 `get_template_spec` 读取模板规范，用 `list_products` 查看商品。确认店铺和商品后，调用 `save_to_draft` 保存草稿，再用 `get_tasks` 查询结果。完整工具清单

## 星数曲线

```mermaid
xychart-beta
    title "XXm222/ecommerce-batch-listing 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 41 --> 48
    line [42, 44, 45, 46, 47, 47]
```

2026-12-16 42 → 2026-12-23 47（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b3474012ab6a` · [字段定义](../../DATASET.md)*
