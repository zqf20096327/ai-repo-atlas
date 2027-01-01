# jsh135790/AIGC-Gallery

⭐ 22 · TypeScript · GPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/jsh135790/AIGC-Gallery) · [官网](https://aigc-gallery-three.vercel.app) · 个人维护 · 中文 README

**本地浏览器端 AI 图片管理器：图库、画师串库与 PNG 元数据工具**

完全在浏览器中运行的本地 AI 图片管理工具，无需账号、后端或 API Key。提供 AIGC 图库（导入/筛选/搜索/批量操作）、画师串画廊（分组、评分、提示词复制与 JSON 导入导出）、画布（混合画师生成 SD/NovelAI 语法的画师串）、元数据编辑器与查看器（支持 SD WebUI、NovelAI、ComfyUI PNG 格式）。图库可存于本地文件夹或 IndexedDB，数据不上传服务器；构建产物为单个 index.html，可离线使用或部署到静态站点。本地文件夹存储功能依赖 File System Access API，Firefox/Safari 暂不支持该模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完全浏览器本地运行，无需账号、后端或 API Key，构建产物为单个 index.html
- 读取与编辑 SD WebUI / NovelAI PNG 元数据，查看 ComfyUI 工作流元数据
- 本地文件夹与浏览器 IndexedDB 双向迁移，带完整备份与 SHA-256 校验恢复
- 画布功能混合多位画师，生成 SD 或 NovelAI 语法的融合画师串

## 适用场景

- 整理本地收藏的 AI 生成图片并按标签、文件夹筛选检索
- 管理画师串资料并生成融合画师串用于出图
- 查看或修改 AI 图片的生成参数与提示词元数据
- 在更换浏览器或重装系统前对图库做完整备份与恢复

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L17: AIGC Gallery 是一款完全在浏览器中运行的本地 AI 图片管理工具，无需账号、后端或 API Key。图库可保存在本地文件夹（原图以普通文件存储，可置于任意磁盘路径），也可保存在浏览器的 IndexedDB 中；设置保存
> L25: |AIGC 图库|拖拽或批量导入图片，按文件夹和标签筛选，搜索、收藏、批量删除，切换网格与瀑布流视图|
> L174: |本地文件夹存储|需要 File System Access，推荐 HTTPS / localhost；直接打开 HTML 时每次会话需重新选择文件夹|暂不支持，仅可使用浏览器存储|

## 星数曲线

```mermaid
xychart-beta
    title "jsh135790/AIGC-Gallery 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-17", "2026-12-24", "2026-12-28", "2027-01-01"]
    y-axis "stars" 16 --> 23
    line [17, 18, 19, 20, 22, 22]
```

2026-12-02 17 → 2027-01-01 22（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a35b8493ed2c` · [字段定义](../../DATASET.md)*
