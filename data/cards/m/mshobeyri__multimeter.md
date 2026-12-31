# mshobeyri/multimeter

⭐ 15 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/mshobeyri/multimeter) · [官网](https://mmt.dev) · 个人维护

**Git 原生的 VS Code API 测试工具，AI 可生成并运行测试**

Multimeter 是面向 VS Code 与 CI 的 REST 客户端和 API 测试工具：API 测试以 YAML .mmt 文件形式存于 Git 仓库，可在 VS Code 扩展中编写、运行并查看结果，也支持多步测试、套件、Mock 服务器、文档生成与报告。协议覆盖 HTTP、WebSocket、GraphQL 与 gRPC。AI 相关机制包括：通过 MCP（mmt-mcp）向 AI 提供 scaffold_test/validate/format/run 工具；测试中的 Judge 步骤用模型对 API 回答做语义相似度或开放式评判，可接入 Ollama 或云端模型；另提供 testlight CLI 与 GitHub Action 用于流水线。声明无需账号、无云锁定，采用 Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- API 测试以 YAML .mmt 文件存于 Git，支持 PR 审查与版本管理
- MCP 工具（scaffold_test/validate/format/run）供 AI 生成并运行测试
- Judge 步骤用模型评判 API 回答，支持 Ollama 或云端模型
- 支持 HTTP、WebSocket、GraphQL、gRPC 协议

## 适用场景

- 把 API 测试放进仓库随代码一起做 PR 审查
- 让 AI 助手根据 API 描述自动生成测试文件
- 在 GitHub Actions 流水线跑 API 测试并产出 JUnit 报告
- 用本地 Ollama 模型评判 API 回答质量

## 场景标签

 · 领域:开发者工具/API 测试

## 证据(README 行号)

> L44: **Multimeter** brings your API tests into the repo as a set of YAML `.mmt` files. That can be as simple as one HTTP
> L110: Cursor, Copilot, and Claude write and run the same `.mmt` files you edit in VS Code. MCP (`mmt-mcp`) gives them `s
> L112: **Judge** an API answer in the same test. Compare semantic similarity to an expected reply, or check something ope

## 星数曲线

```mermaid
xychart-beta
    title "mshobeyri/multimeter 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-31"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-02 14 → 2026-12-31 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b062170f305a` · [字段定义](../../DATASET.md)*
