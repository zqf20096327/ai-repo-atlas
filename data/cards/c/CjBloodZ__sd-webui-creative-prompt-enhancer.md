# CjBloodZ/sd-webui-creative-prompt-enhancer

⭐ 6 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/CjBloodZ/sd-webui-creative-prompt-enhancer) · 个人维护

**SD WebUI Forge NEO 扩展：把简短提示词扩写为创意提示词**

面向 SD WebUI Forge / Forge NEO 的扩展插件，将俄语或英语的简短提示词扩写为包含主体、构图、光影、色彩等要素的详细提示词，并提供针对 Krea 2、Qwen 2.1、MOSS Image 的 DiT latent 增强。默认用 Phi-4 14B 4-bit 模型生成文本，采用 VRAM 换入换出机制避免与 Forge 主模型冲突，模型权重在首次点击 Enhance 时按需自动下载。安装方式为通过 Forge 的 Extensions 面板从 git URL 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双语文本增强：俄语/英语短提示词扩写为详细生成提示词
- Phi-4 (14B, 4-bit) 默认模型，权重首次使用时按需自动下载
- VRAM swap 机制：文本生成期间临时卸载 Forge 主模型
- 对 Krea 2 / Qwen 2.1 / MOSS Image 提供硬件级 DiT latent 增强

## 适用场景

- 在 Forge NEO 中一键把简单想法扩写成电影感提示词
- 对 Krea 2 等模型增强复杂提示词下的生成细节与锐度
- 俄语用户以母语书写提示词进行图像生成

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L9: An extension for **Forge NEO** that transforms simple short prompts (in Russian or English) into creative, cinematic
> L15:  - **Phi-4 (14B, 4-bit) (Default)**: Featuring a compact architecture of just 14B parameters, Phi-4 performs on par
> L18:  - **Use Model Text Encoder**: Enhances prompts using the active Forge preset's native text encoder (**Krea 2**, **

## 星数曲线

```mermaid
xychart-beta
    title "CjBloodZ/sd-webui-creative-prompt-enhancer 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-03 3 → 2026-12-14 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `41d3a1f84174` · [字段定义](../../DATASET.md)*
