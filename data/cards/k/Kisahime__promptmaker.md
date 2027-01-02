# Kisahime/promptmaker

⭐ 15 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Kisahime/promptmaker) · 个人维护

**本地桌面提示词工作室：生成适配各图像模型的 prompt 并直接出图/出视频**

Windows 桌面应用，用户用自然语言描述想法或从约 800 个预设组合构建提示词，按目标模型（FLUX.2、SDXL、Pony、Illustrious、Anima、Qwen-Image、Midjourney V7、GPT Image 等）格式化输出；可直连 Forge/AUTOMATIC1111 或 ComfyUI 生成图像，Video maker 用 Wan2GP 把故事转为 MP4。AI 功能可选，通过 Ollama、LM Studio、llama.cpp、KoboldCpp、vLLM 或任意 OpenAI 兼容服务接入本地 LLM。默认全部本地运行，8 GB GPU 可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 800 个预设、通配符、A/B 对比与 X/Y/Z 网格的提示词构建
- 直连 Forge / AUTOMATIC1111 / ComfyUI 的图像生成与自动 refine 循环
- Face Swap（IP-Adapter + 分割自动遮罩）与 Wan2GP 视频 maker
- 本地视觉模型自动路由：Image to Prompt、自动打标、LoRA 训练打标

## 适用场景

- 为 FLUX / SDXL 等模型快速写出格式正确的提示词
- 在本地 Forge/ComfyUI 工作流中批量生成并精修图像
- 用 Wan2GP 把一个故事脚本变成成片 MP4
- 离线环境下用本地 LLM 打分、分析并迭代 prompt

## 场景标签

`提示工程` `图像生成` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A local desktop studio for writing AI image prompts.** You can describe an idea in plain words, build a prompt fro
> L7: Everything runs on your own computer by default, and nothing is downloaded without asking. The AI features are optio
> L14: - **Creative tools**: Face Swap, Wallpaper mode, Characters, Storyboards & comics, and a Video maker that turns a s

## 星数曲线

```mermaid
xychart-beta
    title "Kisahime/promptmaker 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 16
    line [10, 11, 13, 14, 15, 15]
```

2026-12-03 10 → 2027-01-02 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `a2a251d8bcc1` · [字段定义](../../DATASET.md)*
