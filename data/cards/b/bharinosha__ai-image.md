# bharinosha/ai-image

⭐ 62 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/bharinosha/ai-image) · [官网](https://bharinosha.github.io/ai-image/) · 个人维护

**面向 AI 图像生成用户的提示词构建 CLI 工具**

Python 编写的命令行工具，用于构建 AI 图像生成提示词：提供 1:1、16:9、4:5、9:16 宽高比预设、提示词结构检查（linter）和可导出的提示词包。FAQ 明确说明不调用图像生成 API，只生成提示词与预设参数。通过 git clone 源码配合 pip 安装依赖运行，并附示例输出展示 token 数与尺寸信息。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 1:1、16:9、4:5、9:16 宽高比预设并输出对应分辨率
- 内置提示词结构 linter 检查
- 可导出提示词包
- 明确声明不调用图像生成 API

## 适用场景

- 为图像生成模型快速构造带宽高比预设的提示词
- 检查提示词结构是否符合规范
- 批量管理和导出提示词模板

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L9:  AI image toolkit: prompt builder, aspect-ratio presets and a prompt-quality checklist for AI image generators.
> L39: **Do you call an image API?** — No — it builds prompts and presets only.

## 星数曲线

```mermaid
xychart-beta
    title "bharinosha/ai-image 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 66
    line [13, 62, 62]
```

2026-12-21 13 → 2026-12-25 62（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `1987493c8f4d` · [字段定义](../../DATASET.md)*
