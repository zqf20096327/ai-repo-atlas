# northflank/skills

⭐ 41 · JavaScript · 推送 2026-11-24 · [GitHub](https://github.com/northflank/skills) · [官网](https://northflank.com) · 组织维护

**让编码 agent 部署与管理 Northflank 工作负载的技能包**

Northflank 官方发布的 agent skill：为编码 agent 提供在 Northflank 上部署、运维与自动化工作负载的指导与参考，覆盖服务、任务、addons、预览环境、发布流程、沙箱、GPU 工作负载、域名、密钥、模板、BYOC/BYOK 以及 API 与 CLI。支持通过 `nf agent setup` 接入 MCP，或以插件形式安装到 Claude Code / Codex，也可经 Skills CLI 或手动复制目录安装到 Cursor、OpenCode、Windsurf 等。参考文档由 Northflank 的 llms.txt 索引重建生成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Claude Code、Codex、Cursor、OpenCode、Windsurf 等多种编码 agent 的安装方式
- 通过 nf agent setup 安装技能并同时连接 Northflank MCP 服务器
- 覆盖服务/任务/addons/预览环境/GPU 工作负载等部署运维参考
- 参考文档从 Northflank llms.txt 索引自动重建

## 适用场景

- 在对话中让 agent 直接部署镜像服务到 Northflank
- 为分支创建预览环境并接入数据库 addon 凭据
- 让 agent 用 Northflank CLI 排查服务内问题
- 编写部署到 GPU 节点池的工作负载模板

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: An agent skill for deploying, operating, and automating workloads on Northflank. Includes guidance and references fo
> L101: For guided deployments and resource management from your coding agent, connect the Northflank MCP server. The skil

## 星数曲线

```mermaid
xychart-beta
    title "northflank/skills 星数(近 6 点)"
    x-axis ["2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-12-02"]
    y-axis "stars" 37 --> 42
    line [39, 38, 39, 40, 41, 41]
```

2026-10-30 39 → 2026-12-02 41（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `2440e473ecb4` · [字段定义](../../DATASET.md)*
