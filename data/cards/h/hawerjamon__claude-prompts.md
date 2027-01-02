# hawerjamon/claude-prompts

⭐ 435 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/hawerjamon/claude-prompts) · [官网](https://hawerjamon.github.io/claude-prompts/) · 个人维护 · 中文 README

**给 Claude Code 用户的手绘画风提示词配方集（23 套）**

以 Claude Code skill 形式分发的提示词配方库，收录 23 套手绘与插画画风（蜡笔/水墨/纸雕/像素/软胶潮玩等），含 3.1 稳定变体的四段流程。使用时告知要画的内容与画风，按定画风→取配方→填占位符→处理比例→输出 prompt 五步生成可直接使用的提示词或带参考图的 JSON 调用包；本身不生成图片，由用户的图像工具执行。通过 git clone 下载并以 Python 脚本检查安装、列出菜单、渲染提示词，参考图由 manifest 记录公开地址与 SHA-256 并提供下载校验脚本。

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

- 23 套手绘/插画画风提示词配方，含稳定变体四段流程
- 五步流程输出完整提示词或带参考图的 JSON 调用包
- 默认不生图，仅输出提示词由用户图像工具执行
- 参考图清单记录公开地址与 SHA-256 并附下载校验脚本

## 适用场景

- 在 Claude Code 中按指定画风快速得到图像生成提示词
- 为图像工具批量生成带比例参数的提示词调用包
- 维护与校验提示词配方所依赖的参考图资源

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: # Claude提示词 · Claude Prompts（手绘风格配方 23 套）
> L7: **Claude Code skill：手绘与插画画风提示词配方** — 23 套画风（蜡笔 / 水墨 / 线条漫画 / 水粉绘本 / 纸雕 / 像素 / 软胶潮玩），输入「画什么 + 用哪种画风」，输出完整提示词或带参考图的 JS
> L15: **默认不生图**，由你的图像工具执行。

## 星数曲线

```mermaid
xychart-beta
    title "hawerjamon/claude-prompts 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 434 --> 436
    line [435, 435]
```

2026-12-30 435 → 2027-01-02 435（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `6b1db9d7d71d` · [字段定义](../../DATASET.md)*
