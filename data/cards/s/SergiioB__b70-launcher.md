# SergiioB/b70-launcher

⭐ 15 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/SergiioB/b70-launcher) · [官网](https://xecores.com/match) · 个人维护

**在 Intel Arc Pro B70 上运行本地 LLM 推理的 Linux 桌面启动器**

面向 Intel Arc Pro B70 显卡的 Linux 本地推理启动器：内置模型库，按模型匹配引擎配方（vLLM XPU / llama.cpp SYCL / OpenVINO / EXL3），提供 dry-run 命令预览后启动并测试，可运行期间查看速度、tokens、显存与功耗。纯 Python 标准库实现，无 pip 依赖；所有容器引擎经 Docker 运行，镜像按 digest 锁定且下载需显式确认。支持多卡配方、会话在重启后被重新接管、用量按 agent 统计。限制：需要 B70 硬件与 xe 内核驱动、Docker 20.10+；EXL3 配方另需免密 sudo。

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

- 按模型自动匹配四种引擎配方（vLLM XPU / llama.cpp SYCL / OpenVINO / EXL3），dry-run 预览完整命令
- 镜像按 digest 锁定，下载需确认并显示压缩/解压体积与磁盘余量检查
- 运行会话跨重启存活并被重新接管；按 agent 统计请求与 tokens 用量
- 可从启动器直接打开 DeepSeek、Codex、OMP 等 agent

## 适用场景

- 在 Intel Arc Pro B70 上本地启动并测试开源大模型
- 为本地模型接多个 coding agent 并分别统计用量
- 多卡环境下避免占用驱动桌面的显卡做推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: Local desktop launcher for LLM inference on the Intel Arc Pro B70. Model library → recipe pick (vLLM XPU / llama.cp
> L34: **How it works:** pick a model → pick an engine recipe (vLLM XPU / llama.cpp SYCL / OpenVINO / EXL3) → inspect the 

## 星数曲线

```mermaid
xychart-beta
    title "SergiioB/b70-launcher 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-13", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-04 13 → 2027-01-02 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `dbd5b96d6ef2` · [字段定义](../../DATASET.md)*
