# my-piper/piper

⭐ 18 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/my-piper/piper) · [官网](https://piper.my) · 组织维护

**给开发者用的可视化 AI 流水线编辑与运行平台**

Piper 是开源的 AI 流水线构建器：在画布上拖拽节点并连线组成工作流，每个节点是一个 JavaScript run 函数，可在 playground 中运行并查看图片/文本/音频等输出画廊。流水线可冻结为 Deploy，通过带 API token 的 HTTP 接口调用，也可作为 MCP 工具供 agent 客户端连接。流水线与节点以 YAML 存储，节点逻辑运行在 Deno 沙箱；通过单一 Docker 镜像自托管，依赖 MongoDB、Redis、Kafka、ClickHouse 与 S3 兼容存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 画布式流水线编辑，节点为 JS 函数（Deno 沙箱运行）
- 流水线可发布为 HTTP API 与 MCP 工具
- 四种执行类型（rapid/regular/deferred/protracted）带各自并发与限流
- 流水线与节点为 YAML + JSON Schema，支持导入导出

## 适用场景

- 为高负载项目可视化编排模型与脚本流水线
- 把流水线一键发布为 HTTP API 供外部调用
- 把流水线作为 MCP 工具接入 agent 客户端
- 团队共享项目并管理访问（OAuth/OIDC）

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Piper is an open-source builder for AI pipelines. Compose models and scripts
> L49: Every Deploy is also an MCP tool. Connect
> L79: Piper ships as one Docker image, `ghcr.io/my-piper/piper`, built from

## 星数曲线

```mermaid
xychart-beta
    title "my-piper/piper 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-22"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-23 17 → 2026-12-22 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8e164f947541` · [字段定义](../../DATASET.md)*
