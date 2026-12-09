# jaeseok614/ai-hardware-fit

⭐ 44 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/jaeseok614/ai-hardware-fit) · [官网](https://jaeseok614.github.io/ai-hardware-fit/) · 个人维护

**选一块 GPU，得到可运行的 AI 模型、量化与显存/速度预估**

一个网页工具：用户选择或搜索 GPU（160 种预设，含 NVIDIA/AMD/Intel/Apple Silicon/笔记本），返回可运行的 AI 模型各 3 个、推荐量化、VRAM 与速度范围，并给出 Ollama/llama.cpp/vLLM/MLX 的可复制运行命令。数据覆盖 LLM、嵌入、重排、OCR/VLM、图像视频、STT/TTS 共 353 种模型；速度按同条件实测/实测校正/计算估算分级标注，不使用登录、不发送输入。另提供模型→GPU 反向查找、多模型 GPU 布置规划、基础设施估算与 Excel/PDF/Docker Compose 输出。本地开发需 Node.js 20+。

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

- 160 种 GPU 预设与自定义规格输入，353 种模型覆盖 LLM/嵌入/OCR/VLM/语音等
- 输出 Ollama、llama.cpp、vLLM、MLX 的运行配置与命令
- VRAM 计算与速度依据分级标注（同条件实测/实测校正/计算估算）
- VRAM–性能前沿表、多 GPU 布置规划器、成本与损益平衡比较

## 适用场景

- 买卡或换卡前确认某张 GPU 能跑哪些本地模型
- 为本地部署挑选合适的量化档位与运行命令
- 按预算/功耗/机型条件反查合适的 GPU
- 为多模型服务估算 GPU 资源与成本

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5:  GPU 하나를 고르면 실행 가능한 AI 모델 3개, 권장 양자화, VRAM·예상 속도와 바로 쓸 수 있는 실행 명령어를 보여줍니다.
> L25: 3. `실행 명령어 복사`를 눌러 Ollama 또는 llama.cpp에서 시작합니다.
> L59: - Ollama, llama.cpp, vLLM, MLX 실행 설정과 명령어

## 星数曲线

```mermaid
xychart-beta
    title "jaeseok614/ai-hardware-fit 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-11-10 44 → 2026-12-09 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `51b703e1a951` · [字段定义](../../DATASET.md)*
