# vllm-project/recipes

⭐ 1,144 · JavaScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/vllm-project/recipes) · [官网](https://recipes.vllm.ai) · 组织维护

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
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1097 --> 1148
    line [1101, 1106, 1107, 1114, 1119, 1122, 1125, 1127, 1130, 1131, 1133, 1135, 1138, 1139, 1142, 1144, 1144]
```

2026-12-03 1,101 → 2027-01-02 1,144（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `f38949a2e8e6` · [字段定义](../../DATASET.md)*
