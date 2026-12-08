# jinchenma94/jinchenma-ip-skills

⭐ 74 · Python · MIT · 推送 2026-10-15 · [GitHub](https://github.com/jinchenma94/jinchenma-ip-skills) · 个人维护 · 中文 README

**为文章生成统一画风人物 IP 插图的 Agent Skills**

包含两个 Agent Skills：ip-builder 从一张人物照片或三视图创建可复用的人物 IP；article-illustrations 完整阅读文章后生成插图并给出每张图的建议插入位置。默认柔和 3D 画风，旧版 2D 超现实画风需明确选择；人物版本与画风分开管理，通过 resolve_visuals.py 只读核验解析结果。安装方式为把提示词发给支持 Skills 与文件读写的 AI Agent；图片生成依赖客户端自身的图像生成能力。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从照片或三视图创建人物 IP，三视图提供生成一致性参考
- 完整阅读文章后判断画什么、画几张，并给出插入位置建议
- 人物版本与画风分离管理，默认 3D、旧版 2D 需明确选择
- 默认不修改原文、不覆盖已生成图片

## 适用场景

- 用内置金尘马形象为公众号/博客文章配图
- 把自己的照片做成个人 IP 后持续生成统一角色插图
- 需要每张插图只表达一个核心观点的文章配图工作流

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: 这个仓库包含两个可以独立或配合使用的 Agent Skills：你可以直接使用内置金尘马为文章配图，也可以先从照片创建自己的个人 IP，再让它成为文章中的固定角色。
> L151: - AI Agent 需要支持 Skills 和文件读写。
> L152: - 要直接生成图片，当前客户端需要具备图像生成能力。

## 星数曲线

```mermaid
xychart-beta
    title "jinchenma94/jinchenma-ip-skills 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-08"]
    y-axis "stars" 74 --> 76
    line [75, 75]
```

2026-12-06 75 → 2026-12-08 75（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `9b5f41e86af1` · [字段定义](../../DATASET.md)*
