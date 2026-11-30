# ianustec/openwebui-generate-slides

⭐ 80 · Python · MIT · 推送 2026-11-04 · [GitHub](https://github.com/ianustec/openwebui-generate-slides) · [官网](https://ianustec.com) · 组织维护

**Open WebUI 工具：模型输出 JSON 生成原生可编辑 PPTX**

一个 Open WebUI Tool，接收模型生成的 JSON 规格，用 python-pptx 直接构建原生 .pptx 幻灯片（非 HTML/图片导出），输出文件通过 Open WebUI Files API 保存并在聊天中返回下载链接。提供约 25 种布局、7 类原生 Office 图表、主题系统与 Lucide 图标；支持模板模式（克隆用户 .pptx 模板形状并覆写内容）与生成后编辑（edit_presentation）。安装方式为从 Open WebUI 社区导入或手动粘贴到 Tools 注册表，声明依赖由 Open WebUI 自动安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 用 python-pptx 生成原生可编辑 .pptx（文本、图表、形状）
- 约 25 种布局与 bar/line/pie 等 7 类原生图表
- 模板模式：克隆用户模板形状并在安全区覆写内容
- 生成后可调用 edit_presentation 做字体缩放、文本替换等修正

## 适用场景

- 在 Open WebUI 对话中让模型直接产出可下载的 PPT 演示文稿
- 按企业自有 .pptx 模板批量生成保持视觉风格的幻灯片
- 对已生成的文稿做标题字号、文本换行等小幅修改

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: A Open WebUI **Tool** that generates
> L6: **native PowerPoint (.pptx)** presentations from a JSON spec produced by the model.
> L7: It doesn't export HTML or images: it builds the slides directly with `python-pptx`,

## 星数曲线

```mermaid
xychart-beta
    title "ianustec/openwebui-generate-slides 星数(近 12 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-25", "2026-11-26", "2026-11-30"]
    y-axis "stars" 66 --> 81
    line [67, 68, 69, 67, 73, 74, 76, 77, 78, 79, 80, 80]
```

2026-10-28 67 → 2026-11-30 80（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `50ad2769936d` · [字段定义](../../DATASET.md)*
