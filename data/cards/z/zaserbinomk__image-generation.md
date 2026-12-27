# zaserbinomk/image-generation

⭐ 164 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/zaserbinomk/image-generation) · [官网](https://zaserbinomk.github.io/image-generation/) · 个人维护

**帮助用户挑选扩散模型技术栈并生成可复现参数卡片的 CLI 工具**

一个 Python 编写的命令行工具：从内置 CSV 清单中选取扩散模型技术栈，生成 steps/CFG/seed 预设组合，并导出可复现的参数 JSON 卡片。README 明确说明本工具本身不生成图像，仅做技术栈挑选与预设生成；提供 git clone 加 pip 安装依赖的源码运行方式，附带生态系统项目排名快照与教育用途免责声明。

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

- 内置 CSV 的模型技术栈选择器
- steps/CFG/seed 预设生成器
- 导出可复现的参数 JSON 卡片
- 附生态项目快照排名（LibreChat/diffusers/InvokeAI 等）

## 适用场景

- 生成一套可复现的图像生成参数配置卡片
- 浏览扩散模型相关开源项目快照清单
- 教学场景下了解 image generation 概念

## 场景标签

 · 领域:开发者工具/图像生成参数配置

## 证据(README 行号)

> L9:  Image generation toolkit: pick a diffusion model stack, set steps/CFG/seed presets and export a reproducible params
> L13: - Model stack picker (bundled CSV)
> L39: **Does it generate images itself?** — No — it picks stacks and presets.

## 星数曲线

```mermaid
xychart-beta
    title "zaserbinomk/image-generation 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 3 --> 178
    line [17, 66, 164, 164]
```

2026-12-21 17 → 2026-12-27 164（+147）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `35f065bd091b` · [字段定义](../../DATASET.md)*
