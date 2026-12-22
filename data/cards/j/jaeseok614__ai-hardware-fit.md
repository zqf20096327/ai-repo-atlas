# jaeseok614/ai-hardware-fit

⭐ 44 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/jaeseok614/ai-hardware-fit) · [官网](https://jaeseok614.github.io/ai-hardware-fit/) · 个人维护

**选一块 GPU，得到可运行的 AI 模型、量化、VRAM 与速度估算**

面向想在本地硬件上运行 AI 模型的用户：选择或输入 GPU 型号后，给出可运行模型、推荐量化、VRAM 需求、速度范围与可直接使用的运行命令。覆盖 162 种 GPU 预设与 363 种模型（LLM、嵌入、重排序、OCR/VLM、图像视频、STT/TTS）。结果按实测来源、实测校准与计算估算分级标注，计算方法与数据来源公开。无需安装、登录，不传输输入值。本地开发需 Node.js 20 以上。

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

- 162 种 GPU 预设（NVIDIA/AMD/Intel/Apple Silicon/笔记本），支持手动输入规格
- 363 种模型涵盖 LLM、嵌入、重排序、OCR/VLM、图像视频、STT/TTS
- 速度结果区分同条件实测、实测校准与计算估算并链接出处
- 支持多 GPU、统一内存、系统内存 offload 与 TGP 参数

## 适用场景

- 查看我的 RTX 3060 能跑哪些本地模型并复制运行命令
- 按模型、预算、功耗条件反向挑选 GPU
- 规划多 LLM/RAG/VLM 服务的 GPU 部署与成本估算

## 场景标签

 · 领域:AI 推理基础设施/硬件选型工具

## 证据(README 行号)

> L5:  GPU 하나를 고르면 실행 가능한 AI 모델 3개, 권장 양자화, VRAM·예상 속도와 바로 쓸 수 있는 실행 명령어를 보여줍니다.
> L59: - Ollama, llama.cpp, vLLM, MLX 실행 설정과 명령어
> L66: - 모델·예산·폼팩터·전력 기준 GPU 추천

## 星数曲线

```mermaid
xychart-beta
    title "jaeseok614/ai-hardware-fit 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-11-23 44 → 2026-12-22 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `f3f65ff35a8e` · [字段定义](../../DATASET.md)*
