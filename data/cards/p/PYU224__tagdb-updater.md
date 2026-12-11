# PYU224/tagdb-updater

⭐ 10 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/PYU224/tagdb-updater) · [官网](https://pyu224.github.io/tagdb-updater/) · 个人维护

**供 NovelAI/Stable Diffusion 用户的 Danbooru 日文标签数据集**

从 Danbooru 公开 API 获取标签，按作者/作品名/角色/一般/元五类整理，附带取自 wiki 页 other_names 及社区翻译 CSV 的日文译名，通过 GitHub Actions 每周自动再生成。用户直接下载 dist/ 目录的 CSV/JSON 文件使用，无需运行 Python；提供适配 a1111 tagcomplete、ComfyUI-Custom-Scripts 等工具的格式。日文译名覆盖率约 67.7%，部分译文含机器翻译。为 Danbooru 无关的非官方项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每周经 GitHub Actions 自动从 Danbooru API 再取再生成
- 五类标签文件含 4 列/5 列 CSV、JSON、ComfyUI 专用 txt 等格式
- 日文译名来自 wiki other_names 与社区翻译 CSV，覆盖率 67.7%
- dist/meta.json 提供更新时间与译名来源统计

## 适用场景

- 写 AI 插画提示词时做标签补全与日文对照
- 给 Stable Diffusion WebUI 的 tagcomplete 扩展替换标签库
- 给 ComfyUI 自动补全脚本更新标签列表
- 自建标签管理工具时读取 JSON 数据源

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Danbooruのタグ一覧を**作者／作品名／キャラクター／一般／メタ**のカテゴリ別に、
> L6: AIイラスト生成のプロンプトを書くときのタグ補完・タグ辞書として、
> L27: |`dist/danbooru-comfyui.txt`|ComfyUI-Custom-Scripts の `autocomplete.txt` にそのまま差し替え可能|

## 星数曲线

```mermaid
xychart-beta
    title "PYU224/tagdb-updater 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-11"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-11-29 10 → 2026-12-11 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `415f82c07a3f` · [字段定义](../../DATASET.md)*
