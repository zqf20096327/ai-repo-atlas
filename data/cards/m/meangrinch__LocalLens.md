# meangrinch/LocalLens

⭐ 39 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/meangrinch/LocalLens) · 个人维护 · 中文 README

**本地图片/视频库的离线语义搜索与去重工具**

LocalLens 是一个离线视觉搜索引擎，将本地图片与视频目录索引进 ChromaDB，使用视觉嵌入模型（EmbeddingGemma 2、SigLIP 2）支持自然语言文本查询、以图搜图及图文组合查询，并按相似度阈值查找重复/近重复文件。提供 Gradio Web UI 与 CLI 两种界面，支持递归索引与增量同步、数据库压缩回收磁盘空间，可通过环境变量限制可访问目录。Windows 提供便携包；Linux/macOS 或源码方式需 Python 3.11+ 与 Git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言文本、图像及图文组合三种检索方式
- 基于相似度阈值的重复与近重复图片/视频检测
- 递归目录索引与增量同步，支持数据库压缩
- 可选访问限制（LOCALLENS_ALLOWED_PATHS）

## 适用场景

- 在本地照片库中用文字描述找图
- 上传图片查找视觉相似的素材
- 批量清理重复照片

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: An offline visual search engine for local image and video collections. Indexes directories into ChromaDB using visio
> L50: - **Indexing**: Recursive directory indexing and incremental sync (ChromaDB)
> L54: - **Models**: Vision embedding backbones (EmbeddingGemma 2, SigLIP 2)

## 星数曲线

```mermaid
xychart-beta
    title "meangrinch/LocalLens 星数(近 9 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-17"]
    y-axis "stars" 31 --> 40
    line [32, 33, 34, 35, 36, 37, 38, 39, 39]
```

2026-11-18 32 → 2026-12-17 39（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e1ca42771c43` · [字段定义](../../DATASET.md)*
