# eunomia-bpf/ebpf-knowledge-base

⭐ 10 · Rust · MIT · 推送 2026-12-07 · [GitHub](https://github.com/eunomia-bpf/ebpf-knowledge-base) · [官网](https://ai.eunomia.dev) · 组织维护

**基于 llama_index 的 eBPF 知识库，供开发者检索问答**

基于 llama_index 构建的 eBPF 知识库，数据来源为 bpf-developer-tutorial 教程内容。使用方式有两种：一是通过 Docker 构建镜像并以容器运行，在 4100 端口提供 Web 页面服务，需配置 OPENAI_API_KEY 环境变量；二是通过 pip 安装 requirements.txt 依赖后直接运行 entry.py。面向需要查阅 eBPF 开发知识的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 llama_index 构建，内容源自 bpf-developer-tutorial
- 提供 Docker 镜像方式运行，在 4100 端口提供 Web 服务
- 提供 pip 安装依赖后运行 entry.py 的本地方式

## 适用场景

- 查询 eBPF 开发相关的教程知识
- 在本地或容器内部署一个 eBPF 知识问答服务

## 场景标签

`文档问答` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: An ebpf knowledge base, based on llama_index and bpf-developer-tutorial
> L13: 1. Run `docker build -t ebpf-knowledge-base .` to build the docker image, and use `docker run -e OPENAPI_API_KEY=<Y

## 星数曲线

```mermaid
xychart-beta
    title "eunomia-bpf/ebpf-knowledge-base 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-09 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `c8a934ea6c8e` · [字段定义](../../DATASET.md)*
