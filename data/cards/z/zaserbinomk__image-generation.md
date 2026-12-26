# zaserbinomk/image-generation

⭐ 164 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/zaserbinomk/image-generation) · [官网](https://zaserbinomk.github.io/image-generation/) · 个人维护

**图像生成工具选型助手：挑扩散模型栈并导出参数卡**

一个 CLI 工具包：从内置 CSV 中选择扩散模型技术栈，生成 steps/CFG/seed 预设，并导出可复现的 JSON 参数卡。README 明确说明本工具自身不生成图像，只做技术栈选择与预设生成；附带扫描命令输出该项目所在领域的开源项目列表及内置生态快照。面向希望挑选图像生成技术栈的用户，声明仅用于教育与信息目的。通过 git clone + pip 安装依赖运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型技术栈选择器（内置 CSV）
- Steps/CFG/seed 预设生成器
- 导出可复现的参数 JSON
- 内置该领域开源项目生态快照与扫描输出

## 适用场景

- 挑选图像生成的扩散模型技术栈
- 生成可复现的 steps/CFG/seed 参数组合
- 了解该领域主要开源项目的快照信息

## 场景标签

 · 领域:图像生成/开发者工具

## 证据(README 行号)

> L9:  Image generation toolkit: pick a diffusion model stack, set steps/CFG/seed presets and export a reproducible params
> L39: **Does it generate images itself?** — No — it picks stacks and presets.

## 星数曲线

```mermaid
xychart-beta
    title "zaserbinomk/image-generation 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-26"]
    y-axis "stars" 3 --> 178
    line [17, 66, 164]
```

2026-12-21 17 → 2026-12-26 164（+147）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `56e3ea418e65` · [字段定义](../../DATASET.md)*
