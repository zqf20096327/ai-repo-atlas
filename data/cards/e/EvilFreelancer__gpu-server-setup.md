# EvilFreelancer/gpu-server-setup

⭐ 17 · Python · MIT · 推送 2026-11-01 · [GitHub](https://github.com/EvilFreelancer/gpu-server-setup) · [官网](https://github.com/EvilFreelancer/rpa-skills) · 个人维护 · 中文 README

**把带 NVIDIA/Intel Arc GPU 的 Linux 服务器配置为 LLM 推理环境的 Agent 技能**

以 SKILL.md 形式分发的 agent 技能，指导 agent 从裸 Debian/Ubuntu 系统搭建可验证的 Docker + GPU 推理栈：官方 CUDA apt 源装 NVIDIA 驱动、强制内核头文件校验、Intel Arc 的 i915/xe 驱动与 Resizable BAR 检查、NVIDIA Container Toolkit 与 GPU 直通，各层之间设硬性验证门（check.sh 自动执行），不通过则不继续。另含可选的 vLLM/Ollama/OpenWebUI/Infinity compose 预设、GPU 功耗上限持久化、Intel Arc 机箱风扇与 ASPM 省电脚本。范围限定 Debian 10–13 与 Ubuntu 20.04–24.04 x86_64，不支持 AMD/ROCm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分层验证门：lspci→nvidia-smi/i915/xe→GPU-in-Docker→服务健康，失败不越过
- vLLM/Infinity/OpenWebUI/Ollama 的 docker-compose 预设与参数说明
- GPU 功耗上限经 systemd 持久化（nvidia-smi -pl / Intel power1_max）
- Intel Arc 专向内容：xe/i915 对比、it87 风扇、ASPM L1 空闲降耗脚本

## 适用场景

- 把装有两张 RTX 4090 的干净 Ubuntu 服务器准备好跑 vLLM 和 OpenWebUI
- 在 Debian 上装 NVIDIA 驱动和 CUDA 并让 Docker 能访问 GPU
- 容器看不到 GPU（nvidia-smi 宿主可用）这类故障的排查
- 为紧闭机箱里的双 Arc A770 配置散热与空闲功耗

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: An agent skill that prepares a **Linux server with NVIDIA or Intel Arc GPUs**
> L39: - **Inference presets (optional)** — the mandatory deliverable is the verified
> L72: The skill is distributed through the rpa-skills catalog

## 星数曲线

```mermaid
xychart-beta
    title "EvilFreelancer/gpu-server-setup 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-28", "2026-12-29"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-11-30 15 → 2026-12-29 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `610bbc9865bb` · [字段定义](../../DATASET.md)*
