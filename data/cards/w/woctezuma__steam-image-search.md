# woctezuma/steam-image-search

⭐ 12 · Jupyter Notebook · MIT · 推送 2026-12-25 · [GitHub](https://github.com/woctezuma/steam-image-search) · 个人维护

**用自然语言在 Steam 游戏图片中做语义搜索**

基于 OpenAI CLIP（Vision Transformer 架构）对 29,982 张 Steam 纵向封面图片（300x450）预计算特征，支持文本自然语言查询与以图搜图两种检索方式。提供 Jupyter/Colab 笔记本（交互搜索、批量对比、导出 CSV/JSON）与本地 Streamlit Web 应用；数据文件首次运行时下载并经 SHA-256 校验。面向想在 Steam 游戏库中做图片检索的用户。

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

- CLIP 预计算特征的文本/图片语义检索
- Colab 笔记本与 Streamlit Web 应用两种使用方式
- 批量查询对比与 CSV/JSON 结果导出
- 数据文件 SHA-256 校验

## 适用场景

- 用一句自然语言描述找 Steam 游戏封面
- 上传图片反查相似的游戏
- 批量对比多组查询词并导出结果

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: The goal of this repository is to search for images on [Steam][steam-store] using natural language queries.
> L9: Image features have been pre-computed, using OpenAI's [CLIP][openai-clip] model based on [Vision Transformer][google
> L38: The web app supports both text-based and reverse image search with CSV export. Data files are downloaded into `data

## 星数曲线

```mermaid
xychart-beta
    title "woctezuma/steam-image-search 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-21 12 → 2026-12-26 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3da467442b5f` · [字段定义](../../DATASET.md)*
