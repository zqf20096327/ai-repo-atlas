# eyecan-ai/pipelime-python

⭐ 20 · Python · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/eyecan-ai/pipelime-python) · [官网](https://pipelime-python.readthedocs.io/) · 组织维护

**面向数据科学家/ML 工程师的数据处理流水线库与 CLI**

Pipelime 是构建数据处理工作流的 Python 库和命令行工具：从磁盘读取数据集、惰性变换后写回，支持将命令组合成 DAG 数据流图执行，并可为自己的包生成可配置的 CLI。核心模块包括 SamplesSequence 序列处理、Piper DAG 执行器、Choixe 配置语言、pydantic 工具层。明确不做模型训练/服务、集群调度和 Web UI；数据采用 Underfolder 文件系统格式存储，多进程并行开箱即用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SamplesSequence 数据管道 API，支持多进程并行与 yaml/json 序列化
- Piper 管理和执行命令 DAG，提供进度回调与 checkpoint 续跑
- Choixe 配置语言支持变量、循环、switch、参数扫描
- PipelimeApp 可为用户自己的包复用整套 CLI 机制

## 适用场景

- 读写和变换本地数据集，准备训练数据
- 把多个数据处理命令编排成 DAG 一次执行
- 给自己的 Python 包快速生成命令行接口
- 将数据序列包装为 PyTorch dataset 供训练使用

## 场景标签

`工作流自动化` `MLOps` · 领域:效率与自动化

## 证据(README 行号)

> L8: Pipelime is a Python library and command line tool for building data-processing
> L17: configuration language. It does not train or serve models, schedule jobs on a cluster
> L34: - **data processing scripts**: use the powerful `SamplesSequence` and create your own data processing pipelines, wi

## 星数曲线

```mermaid
xychart-beta
    title "eyecan-ai/pipelime-python 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-10", "2026-12-21"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-22 19 → 2026-12-21 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `55c48d0c4537` · [字段定义](../../DATASET.md)*
