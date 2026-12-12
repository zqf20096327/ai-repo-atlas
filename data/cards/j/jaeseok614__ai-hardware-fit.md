# jaeseok614/ai-hardware-fit

⭐ 44 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/jaeseok614/ai-hardware-fit) · [官网](https://jaeseok614.github.io/ai-hardware-fit/) · 个人维护 · 中文 README

**帮用户按 GPU 型号查可运行 AI 模型与运行命令的选型工具**

网页工具：选择或搜索 GPU（含 160 个预设与自定义规格）后，给出可运行的 AI 模型候选（357 个，覆盖 LLM、嵌入、重排、OCR/VLM、图像、语音）、推荐量化档位、VRAM 需求、速度区间以及 Ollama/llama.cpp/vLLM/MLX 的运行命令。结果将 VRAM 计算与速度依据分级标注（实测/实测校准/计算估算），无需安装与登录。另提供模型→GPU 反向推荐、多模型 GPU 部署规划、成本与盈亏平衡估算，产出 Excel/PDF/Docker Compose 等文件。本地开发需 Node.js 20+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 160 个 GPU 预设（NVIDIA/AMD/Intel/Apple Silicon/笔记本）与自定义规格输入
- 357 个模型覆盖生成式 LLM、嵌入、重排、OCR/VLM、图像视频、STT/TTS
- VRAM 计算与速度依据分级标注：同条件实测/实测校准/计算估算
- 反查推荐、多 GPU 部署规划、云/自建成本与盈亏平衡对比

## 适用场景

- 买卡或选卡前估算自己的显存能跑哪些本地模型
- 拿到运行命令后直接在 Ollama 或 llama.cpp 上启动
- 按预算、功耗、用户量规划 AI 基础设施并估算成本

## 场景标签

 · 领域:AI 基础设施/硬件选型工具

## 证据(README 行号)

> L5:  GPU 하나를 고르면 실행 가능한 AI 모델 3개, 권장 양자화, VRAM·예상 속도와 바로 쓸 수 있는 실행 명령어를 보여줍니다.
> L59: - Ollama, llama.cpp, vLLM, MLX 실행 설정과 명령어

## 星数曲线

```mermaid
xychart-beta
    title "jaeseok614/ai-hardware-fit 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-11-13 44 → 2026-12-12 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `5155b8444fa7` · [字段定义](../../DATASET.md)*
