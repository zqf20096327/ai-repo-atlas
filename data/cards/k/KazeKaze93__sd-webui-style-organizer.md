# KazeKaze93/sd-webui-style-organizer

⭐ 42 · TypeScript · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/KazeKaze93/sd-webui-style-organizer) · 个人维护

**SD WebUI 的网格画廊式提示词风格选择扩展**

Stable Diffusion WebUI（Forge/reForge/A1111）的浏览器端扩展，用可视化网格画廊替代默认风格下拉框，支持分类浏览、多 CSV 源过滤去重、收藏、拖拽排序、预设与备份导入导出、缩略图生成及磁盘扫描的 LoRA 卡片视图。提供 {sg:类别} 通配符语法，在生成时的处理钩子内展开为随机风格提示词。仅加载 javascript/*.mjs 与处理脚本的宿主可用，旧版 A1111 不加载其脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分类浏览、多 CSV 源过滤与 All Sources 去重视图
- 预设、备份、导入/导出与缩略图生成/上传工具
- 从磁盘只读扫描 LoRA 并按子文件夹分组展示（可手动抓取 CivitAI 标题）
- {sg:…}/{sgd:…} 通配符在生成时展开，嵌套最多 3 层解析

## 适用场景

- 在 WebUI 里用网格画廊快速浏览和套用大量提示词风格
- 管理多个风格 CSV 文件并按来源区分重名风格
- 用通配符在生成时随机抽取类别内风格组合提示词

## 场景标签

`图像生成` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Style Grid for Stable Diffusion WebUI (Forge, reForge, A1111)
> L3: Style Grid replaces the default style dropdown with a fast, visual interface for browsing, selecting, and applying s

## 星数曲线

```mermaid
xychart-beta
    title "KazeKaze93/sd-webui-style-organizer 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-12", "2026-11-14", "2026-12-06"]
    y-axis "stars" 39 --> 43
    line [40, 41, 42, 42]
```

2026-11-06 40 → 2026-12-06 42（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `8b8d03b64d2e` · [字段定义](../../DATASET.md)*
