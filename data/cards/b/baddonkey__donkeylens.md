# baddonkey/donkeylens

⭐ 13 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/baddonkey/donkeylens) · 个人维护

**本地优先的照片视频库桌面工具，支持元数据与本地 AI 内容搜索**

面向 Windows/macOS/Linux 的本地照片与视频收藏检索工具：支持 EXIF/IPTC/XMP 等嵌入式元数据的全文与结构化过滤搜索，并可在本地模型就绪后按图像内容进行 AI 语义搜索。索引、搜索与缓存均在本机运行，数据库可用密码加密；提供图像集分组、重复项审查回收、回收站恢复、自定义标签 sidecar、可配置的派生导出，以及应用内可选的 MCP 服务器接口，支持五种界面语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- EXIF/IPTC/XMP 元数据的全文与结构化过滤搜索
- 本地 AI 模型驱动的图像内容语义搜索与 AI Full Scan 索引重建
- 索引与缓存本地化，数据库密码加密（SQLCipher）
- 可选 MCP 服务器，支持批量标签更新与图像集分页

## 适用场景

- 在大规模本地照片/视频库中按拍摄参数或画面内容查找图片
- 审查并清理重复照片，误删可从回收站恢复
- 为图片批量添加可搜索的自定义标签与描述并导出派生副本

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L19: - **Search by image meaning:** Find photos by visual content with local AI search after its model is available. See
> L26: - **Keep the index local:** Password-protected databases encrypt the index and supported thumbnail, preview, and AI

## 星数曲线

```mermaid
xychart-beta
    title "baddonkey/donkeylens 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-28 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9906a6fde615` · [字段定义](../../DATASET.md)*
