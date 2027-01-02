# FutureAtoms/karpathy-ladder

⭐ 11 · Python · MIT · 推送 2026-10-04 · [GitHub](https://github.com/FutureAtoms/karpathy-ladder) · [官网](https://github.com/FutureAtoms/karpathy-ladder) · 组织维护

**让 Claude Code 按阶梯格式输出易懂解释的技能插件**

受 Karpathy 2026-10-02 帖子启发的非官方 Claude Code 技能：把解释请求按四档阶梯交付——ASD-STE100 受控英语散文、自包含 HTML 图表页、工程图纸式规格表（HTML+PDF）、Manim+本地语音旁白的 3b1b 风格视频。技能自动选择能完整回答问题的最低档位，显式格式请求优先；生成的每页无需构建步骤即可从 file:// 打开，并运行两个本地 Python 检查器自检。依赖 Python 3、Playwright，视频档另需 Manim、ffmpeg、LaTeX 与 kokoro-onnx。README 附四名 AI 评审者的盲测与评分对比结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四档输出阶梯：STE 散文/图表/规格表/讲解视频
- 两个本地 Python 检查器在交付前校验生成页面
- 页面从 file:// 直接打开，网络请求仅 Google Fonts
- 视频档支持 kokoro-onnx 免费本地语音或 ElevenLabs

## 适用场景

- 让 Claude 用受控英语解释技术概念
- 生成可打印一页的流程图或规格表
- 制作带旁白字幕的自注意力等主题讲解视频

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: **An unofficial Claude Code skill that makes LLM output easy to understand.** Not affiliated with or endorsed by And
> L9: On 2 October 2026 Andrej Karpathy posted that we will spend a lot more time trying to understand the outputs of lang

## 星数曲线

```mermaid
xychart-beta
    title "FutureAtoms/karpathy-ladder 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-12-14", "2026-12-30", "2027-01-02"]
    y-axis "stars" 8 --> 12
    line [9, 10, 11, 11]
```

2026-11-08 9 → 2027-01-02 11（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `2597c688ed3e` · [字段定义](../../DATASET.md)*
