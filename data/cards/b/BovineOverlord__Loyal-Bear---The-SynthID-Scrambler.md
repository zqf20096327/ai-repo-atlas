# BovineOverlord/Loyal-Bear---The-SynthID-Scrambler

⭐ 26 · Python · NOASSERTION · 推送 2026-11-23 · [GitHub](https://github.com/BovineOverlord/Loyal-Bear---The-SynthID-Scrambler) · 个人维护

**去除 AI 生成图像中 SynthID 水印的桌面工具**

Loyal Bear – The SynthID Scrambler 是一个去除图像内嵌 SynthID 隐形水印的工具，作者称适用于截至 2026 年 7 月的 OpenAI 与 Gemini 生成图像。实现方法保密以延长工具寿命。Windows 下双击 run.bat 运行，Linux/macOS 通过 run.sh 运行；首次启动会安装 Python 依赖并下载约 6.9 GB 模型（epicrealismXL_pureFix）。要求 Python 3.10+ 与 8GB 内存，Windows 版经过较多测试，Linux 版未充分测试。许可条款禁止企业与公司代理人使用。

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

- 对 OpenAI 与 Gemini 图像去除 SynthID 水印（作者声明）
- 首次启动自动安装依赖并下载约 6.9 GB 模型
- 提供 run.bat / run.sh 启动脚本与开发者 venv 部署流程
- build_release.py 支持将后端编译为 .pyd 分发

## 适用场景

- 我想去掉 AI 生成图像里自动加上的 SynthID 水印
- 我在本地批处理 OpenAI/Gemini 生成的图片并去除追踪标记

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L9: Upon discovering that other SynthID removal tools do not actually fix this, I created my own. It works on all OpenAI
> L23: The first launch will install Python dependencies, download the model (~6.9 GB), and open the application. Subseque
> L46: - Python 3.10+

## 星数曲线

```mermaid
xychart-beta
    title "BovineOverlord/Loyal-Bear---The-SynthID-Scrambler 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-15", "2026-12-19"]
    y-axis "stars" 21 --> 27
    line [22, 23, 22, 24, 25, 26, 26]
```

2026-11-20 22 → 2026-12-19 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `3d1cbd313370` · [字段定义](../../DATASET.md)*
