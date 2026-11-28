# bidual/awesome-dgx-spark

⭐ 105 · Shell · CC0-1.0 · 推送 2026-11-04 · [GitHub](https://github.com/bidual/awesome-dgx-spark) · 个人维护 · 中文 README

**NVIDIA DGX Spark 个人 AI 超机的工具与指南资源清单**

面向 NVIDIA DGX Spark（GB10 Grace Blackwell 桌面设备，128GB 统一内存）的社区资源聚合清单，收录官方 playbook/skills 与社区项目，按 Setup & Configuration、Inference & Serving（以 vLLM 为主）等章节组织，覆盖环境配置、模型服务、微调、基准测试与日常运维。条目为指向各仓库的一行式描述，附 aarch64/CUDA 13.x/sm_121 平台要点。清单本身不提供可执行软件，安装与运行需跳转至各收录项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 收录官方 NVIDIA dgx-spark-playbooks 与 dgx-spark-skills
- 按设置、推理服务（vLLM）、配置等类别组织条目
- 标注平台要点：aarch64、CUDA 13.x、sm_121、128GB 统一内存、200Gb/s ConnectX-7
- 条目涵盖双机互联、量化、KV cache、内核补丁等主题

## 适用场景

- 入手 DGX Spark 后查找配置与部署指南
- 为 GB10 寻找可用的 vLLM 镜像与推理方案
- 排查 aarch64/sm_121 上的 CUDA 兼容性问题

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: > A curated list of awesome tools, guides, playbooks, and resources for the NVIDIA DGX Spark, the GB10 Grace Blackwe
> L9: ## Contents
> L13: - NVIDIA/dgx-spark-playbooks - Step-by-step DGX Spark playbooks spanning vLLM, SGLang, llama.cpp, NVFP4 quantizatio

## 星数曲线

```mermaid
xychart-beta
    title "bidual/awesome-dgx-spark 星数(近 15 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-28"]
    y-axis "stars" 89 --> 106
    line [90, 91, 92, 93, 94, 90, 98, 99, 100, 101, 102, 103, 104, 105, 105]
```

2026-10-26 90 → 2026-11-28 105（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `8ed97a22631a` · [字段定义](../../DATASET.md)*
