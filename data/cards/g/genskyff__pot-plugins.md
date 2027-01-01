# genskyff/pot-plugins

⭐ 10 · JavaScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/genskyff/pot-plugins) · 个人维护 · 中文 README

**为 Pot 提供多家 LLM 翻译与文字识别插件集合**

面向 Pot 翻译/OCR 工具的插件仓库，收录两套共 18 个插件：文字识别（OCR）插件与翻译插件各覆盖 Claude、DeepSeek、Gemini、Kimi、OpenAI、OpenRouter、xAI、小米 MiMo、Z.ai 九个服务商。用户从 Releases 下载 `.potext` 文件导入 Pot 即可安装；仓库维护者可推送版本 tag 触发 GitHub Actions 自动构建发布全部插件。README 未说明各插件的具体配置方式与依赖要求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文字识别与翻译两类插件，各覆盖 9 家服务商
- 提供 `.potext` 打包文件，在 Pot 中导入安装
- GitHub Actions 自动构建发布所有插件

## 适用场景

- 在 Pot 中接入多家 LLM 服务进行划词翻译
- 在 Pot 中用 LLM 做文字识别（OCR）

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L3: Pot 的 LLM 翻译和文字识别插件集合。
> L37: 从 Releases 下载对应的 `.potext` 文件，然后在 Pot 中导入即可。

## 星数曲线

```mermaid
xychart-beta
    title "genskyff/pot-plugins 星数(近 2 点)"
    x-axis ["2026-12-27", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-27 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `27ac7e3d4b28` · [字段定义](../../DATASET.md)*
