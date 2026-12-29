# janczakb/media-studio

⭐ 5 · PHP · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/janczakb/media-studio) · [官网](https://studio.bjanczak.com/) · 个人维护

**Laravel/Filament 自托管媒体库：组织、预览、编辑与分享资产**

面向 Laravel 应用与 Filament 面板的自托管数字资产管理软件包：提供工作区/文件夹/标签/收藏/评论等媒体组织功能，支持本地与 S3 兼容存储、CDN 交付、租户隔离与基于角色的权限；提供 Filament 组件（Media Picker、FileUpload、Column、Entry 等）与可嵌入的 React 界面；配套 Chrome/Firefox 浏览器扩展（FLEX Capture）用于拖拽保存、批量保存与截图。AI 能力为可选配置：上下文助手、AI 标签与描述、视频分析、OCR、基于 Meilisearch embedder 的语义检索与 AI 图像编辑，各能力独立启用与配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Filament 表单/表格/详情页组件，可复用资产引用而不重复上传
- 可选 AI 能力：上下文助手、AI 标签、视频帧分析、OCR、语义/混合检索、AI 图像编辑
- 浏览器扩展支持拖拽、批量保存、区域截图与右键捕获
- 支持嵌套文件夹、缩略图转换（含 AVIF）、可断点续传与 S3 分片直传

## 适用场景

- 在 Filament 后台集中管理图片、视频与文档并在表单中复用
- 团队协作审核素材并生成带密码/有效期控制的分享链接
- 通过浏览器扩展把网页上的灵感图片存入自己的媒体库
- 需要按语义描述查找文件时启用索引与语义检索

## 场景标签

`语义搜索` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L7:  Self-hosted digital asset management for your Laravel application and Filament panel.
> L169: ## AI that works with your library
> L182: Chat, visual analysis, OCR and embeddings can use different providers. Enabling one does not automatically scan th

## 星数曲线

```mermaid
xychart-beta
    title "janczakb/media-studio 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-28", "2026-12-29"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-03 4 → 2026-12-29 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `afbad3bd7984` · [字段定义](../../DATASET.md)*
