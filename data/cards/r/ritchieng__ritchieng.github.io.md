# ritchieng/ritchieng.github.io

⭐ 70 · Python · 推送 2026-12-06 · [GitHub](https://github.com/ritchieng/ritchieng.github.io) · 个人维护

**个人博客站点源码：深度学习笔记经 GitHub Pages 发布**

该仓库是 ritchieng.com 静态站点的源码，通过 GitHub Pages 发布，内容为作者的深度学习笔记（主题标签含 deep-learning、pytorch、tensorflow）。仓库提供 test.sh 检查页面结构、内部链接与字体负载，manage.sh 支持本地预览；部署流程构建 _site 目录后仅发布该目录。站点提供 /llms.txt 与 /llms-full.txt 作为面向答案引擎的索引，要求与页面正文一致。2024 年前的旧版内容已归档至 archive-pre2024 子仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 站点源码通过 GitHub Pages 静态发布
- test.sh 检查页面结构、内部链接与字体负载，部署前复用同一检查
- 提供 /llms.txt 与 /llms-full.txt 供答案引擎索引
- 旧版站点归档于 archive-pre2024

## 适用场景

- 阅读作者发布的深度学习课程笔记
- 本地预览并校验站点改动后发布
- 为答案引擎提供站点内容索引

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: This repository contains the source code for ritchieng.com, a static site served by GitHub Pages.
> L14: `/llms.txt` is the index for answer engines. `/llms-full.txt` repeats the page copy without the terminal chrome. Bo

## 星数曲线

```mermaid
xychart-beta
    title "ritchieng/ritchieng.github.io 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 69 --> 71
    line [70, 70]
```

2026-11-08 70 → 2026-12-08 70（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `309c1090ab8f` · [字段定义](../../DATASET.md)*
