# ArkanDash/Advanced-RVC-Inference

⭐ 90 · Python · MIT · 推送 2026-11-19 · [GitHub](https://github.com/ArkanDash/Advanced-RVC-Inference) · 个人维护

**面向开发者的 RVC 语音转换推理 Web UI 与 CLI**

围绕 RVC 的推理工具集，提供模型下载器、语音切分、批量推理、训练流水线、实时转换与完整 CLI，以 Web UI（默认端口 7860）和命令行两种方式运行。安装走 git clone + pip 或 PyPI，支持 CUDA GPU 与通过 ZLUDA 在 AMD GPU 上运行，另提供 Google Colab 笔记本。README 列有使用条款，禁止将转换语音用于攻击、冒充、诈骗或售卖等用途。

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

- Web UI 与 CLI 双入口，支持批量推理与实时转换
- 内置模型下载器与语音切分
- 支持 CUDA GPU，ZLUDA 下可自动检测 AMD GPU
- 提供 Colab 笔记本（完整 Web UI 与 headless CLI 两种）

## 适用场景

- 把音频按已训练的 RVC 模型批量转换为指定音色
- 通过浏览器界面快速下载模型并做语音转换推理
- 在 Colab 上无需本地 GPU 运行转换

## 场景标签

 · 领域:音频/语音转换

## 证据(README 行号)

> L3: **A state-of-the-art web UI crafted to streamline rapid and effortless RVC inference — featuring a model downloader,
> L60: rvc-cli infer -m model.pth -i input.wav -o output.wav
> L54: The interface will be available at `http://localhost:7860`.

## 星数曲线

```mermaid
xychart-beta
    title "ArkanDash/Advanced-RVC-Inference 星数(近 4 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-11-06", "2026-11-28"]
    y-axis "stars" 89 --> 92
    line [90, 91, 90, 90]
```

2026-10-26 90 → 2026-11-28 90（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `a1dc303b8296` · [字段定义](../../DATASET.md)*
