# splunk/splunk-mltk-container-docker

⭐ 63 · Jupyter Notebook · Apache-2.0 · 推送 2026-11-20 · [GitHub](https://github.com/splunk/splunk-mltk-container-docker) · [官网](https://splunkbase.splunk.com/app/4607/) · 组织维护

**为 Splunk DSDL 应用构建与部署数据科学/LLM 容器镜像**

Splunk App for Data Science and Deep Learning（DSDL）的容器镜像构建仓库：包含 Dockerfile、构建脚本、Jupyter 配置与示例 notebook。5.2.5 版将镜像合并为五个目标：Golden Image CPU、LLM RAG、Agentic AI、Golden Image GPU 和 Rapids 26.10，基于 Red Hat UBI 9 与 Python 3.12 的多阶段模板构建。镜像经过加固：运行期无编译工具、RPM 白名单、uv.lock 锁定依赖并校验 sha256、基础镜像按 digest 固定。CPU 镜像支持 arm64，GPU 镜像依赖 NVIDIA 驱动 R535+，不支持 Maxwell/Pascal/Volta 架构。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个合并镜像目标：CPU、LLM RAG、Agentic AI、GPU、RAPIDS
- 镜像加固：无运行期编译工具、依赖锁定并哈希校验、基础镜像按 digest 固定
- 支持 amd64 与 arm64（CPU 镜像），GPU 镜像覆盖 Turing 到 Blackwell
- build.sh 一键构建，images.toml 作为配置唯一来源

## 适用场景

- 为 Splunk DSDL 定制包含特定数据科学库的容器镜像
- 部署 LLM RAG 与 Agentic AI 工作负载的运行环境
- 在企业环境中以加固镜像运行 TensorFlow/PyTorch 工作流

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L13: This repository contains the collection of resources, scripts, and testing frameworks that are used build and deplo
> L19: From 5.2.5 all DSDL images are built from one multi-stage template (`docker/Dockerfile`) on Red Hat UBI 9 with Pyth

## 星数曲线

```mermaid
xychart-beta
    title "splunk/splunk-mltk-container-docker 星数(近 2 点)"
    x-axis ["2026-11-07", "2026-12-07"]
    y-axis "stars" 62 --> 64
    line [63, 63]
```

2026-11-07 63 → 2026-12-07 63（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `b5fe5fdef26b` · [字段定义](../../DATASET.md)*
