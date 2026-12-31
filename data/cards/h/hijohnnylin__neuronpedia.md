# hijohnnylin/neuronpedia

⭐ 1,264 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/hijohnnylin/neuronpedia) · [官网](https://neuronpedia.org) · 组织维护

**面向可解释性研究者的开源模型内部机制分析平台**

开源神经网络可解释性平台：提供特征浏览、激活检测、steering、归因图谱、自动解释（autointerp）与打分、搜索过滤、数据导出与上传等功能。本地部署包含四个服务：webapp（前端+API）、inference 推理服务、graph 图谱服务（基于 circuit-tracer）、autointerp 服务（基于 Delphi）。数据库需 Postgres 16+ 与 pgvector，默认本地库为空、无推理服务连接，需通过管理面板导入数据并单独配置推理实例。适合研究语言模型内部特征的科研与开发人员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供激活测试、steering、归因图谱、autointerp 解释与打分等可解释性功能
- inference 服务器按架构自动选择 vLLM/CUDA 后端或 eager PyTorch，复用 Hugging Face 本地缓存
- 本地部署由 webapp/inference/graph/autointerp 四个服务组成，通过 make 命令与 OpenAPI 规范交互
- 提供预加载的推理配置（如 gpt2-small res-jb）并支持自定义模型/SAE 源配置

## 适用场景

- 在本地浏览和搜索模型特征、查看激活与自动解释
- 对自己下载的 SAE/模型做 steering 与激活测试
- 为模型生成归因图谱并做特征自动解释与打分

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7:  Open source interpretability platform
> L9:  api · steering · activations · circuits/graphs · natural language autoencoders · jacobian lens · autointerp · scori
> L31: Every Neuronpedia service runs directly on your machine. Start by setting up your local database.

## 星数曲线

```mermaid
xychart-beta
    title "hijohnnylin/neuronpedia 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1236 --> 1266
    line [1238, 1241, 1242, 1244, 1245, 1249, 1252, 1253, 1254, 1255, 1256, 1257, 1258, 1260, 1261, 1263, 1264]
```

2026-12-02 1,238 → 2026-12-31 1,264（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `57afb33e1d3e` · [字段定义](../../DATASET.md)*
