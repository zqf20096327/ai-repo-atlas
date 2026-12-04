# vllm-project/recipes

⭐ 1,101 · JavaScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/vllm-project/recipes) · [官网](https://recipes.vllm.ai) · 组织维护

**为开发者提供在各硬件上运行 vLLM 模型的社区配方集**

社区维护的 vLLM 运行配方仓库，回答"如何在硬件 Y 上为任务 Z 运行模型 X"。每个配方为结构化 YAML 文件，存放在最了解该模型的项目仓库中，本仓库作为渲染器聚合各来源（vllm、vllm-omni、vllm-metal、vllm-ascend），构建 recipes.vllm.ai 网站与 JSON API。通过 sources.yaml 声明来源渠道、sources.lock.json 锁定提交保证可复现构建，每 20 分钟自动检查更新并校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 配方以 models/<hf_org>/<hf_repo>.yaml 结构化 YAML 维护
- 聚合 vllm/vllm-omni/vllm-metal/vllm-ascend 多个来源仓库并渲染为站点与 JSON API
- sources.lock.json 锁定提交、每 20 分钟自动同步与校验，构建可复现
- overlay 机制仅允许添加键，不能改变 NVIDIA/AMD 命令的渲染结果

## 适用场景

- 查询某个模型在特定硬件上用 vLLM 运行的推荐配置
- 为自家模型提交 vLLM 运行配方
- 追溯某条运行命令对应的 YAML 来源与提交

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: This repo intends to host community maintained common recipes to run vLLM answering the question:
> L122: Each recipe is a structured YAML file at `models/<hf_org>/<hf_repo>.yaml`, kept in the repository of the project t

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/recipes 星数(近 17 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-04"]
    y-axis "stars" 1064 --> 1105
    line [1075, 1076, 1067, 1084, 1085, 1087, 1089, 1090, 1091, 1093, 1094, 1095, 1097, 1098, 1102, 1101, 1101]
```

2026-11-01 1,075 → 2026-12-04 1,101（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `f38949a2e8e6` · [字段定义](../../DATASET.md)*
