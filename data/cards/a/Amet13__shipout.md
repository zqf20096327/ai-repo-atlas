# Amet13/shipout

⭐ 27 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Amet13/shipout) · [官网](https://amet13.github.io/shipout/) · 个人维护

**为研究者打包/检查 LaTeX 投稿源的 CLI 工具**

Rust 编写的 LaTeX 论文投稿工具，属 paperlock→overfull→proofback→shipout 流水线的最后一步。提供 check、flatten、pack 三个命令：展平 \input/\include、按规则去除注释（保留 verbatim 排版不变）、检查缺失图形与 .bbl 等问题，--anonymous 模式按双盲规则检查作者块、致谢、身份链接与邮箱，最终写出包含扁平 main.tex、图形、.bbl 与本地样式文件的投稿/ arXiv 包。使用固定规则，不联网、不调用模型。当前为早期版本，venue 配置与 arXiv 元数据功能尚未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- check/flatten/pack 三命令：检查、展平、打包投稿源
- --anonymous 双盲检查：作者块、致谢、身份链接、邮箱（8 条规则）
- 去注释保持排版不变，verbatim 类环境不动
- 不联网、不使用模型，纯固定规则

## 适用场景

- 投稿双盲会议前检查论文中是否残留身份信息
- camera-ready 或 arXiv 提交前生成整洁的单一目录源码包
- 清理论文工程中的 TODO/FIXME 注释残留

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L10: writes the bundle. It uses fixed rules, never the network and never a model.
> L18: $ shipout check --anonymous paper/main.tex

## 星数曲线

```mermaid
xychart-beta
    title "Amet13/shipout 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-16"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-12-13 27 → 2026-12-16 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `9335276e08b0` · [字段定义](../../DATASET.md)*
