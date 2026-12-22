# AugustusW/codekb-local-bridge

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/AugustusW/codekb-local-bridge) · 个人维护

**本地桥接层：让 CodeKB 无需 AWS 账户在自己机器上运行**

对 awslabs/codekb 的本地化桥接组件：拦截 CodeKB 发出的 AWS 服务调用并转发到自选后端——模型调用走 Claude API，嵌入走 Ollama（bge-m3，主备切换），向量存本地 pgvector，文件存 SeaweedFS。CodeKB 仅通过环境变量配置，代码零修改，已对 CodeKB v1.2.1 测试。支持公共 Git 仓库、zip、私有 GitHub 仓库与自建 Gitea 的分析、搜索与 agent 对话；用户登录功能不可用（仅支持 Amazon Cognito）。默认对发往 Claude 的请求做密钥脱敏，支持 batch 与 bedrock 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 AWS_ENDPOINT_URL 环境变量路由，CodeKB 代码零修改
- 嵌入走 Ollama 本地模型 bge-m3，支持主备回退
- 发往 Claude API 前对已知格式的密钥做脱敏，默认 anthropic 模式
- 提供 preflight 脚本在消耗模型 token 前发现配置错误

## 适用场景

- 本地运行 CodeKB 分析公共或私有 Git 仓库代码库
- 用 Ollama 本地嵌入与 pgvector 替代 AWS 向量服务
- 在无 AWS 账户的环境下使用 CodeKB 的代码知识功能

## 场景标签

 · 领域:开发者工具/本地化部署

## 证据(README 行号)

> L4: The bridge answers the AWS calls CodeKB makes and routes them to services you run or choose:
> L13:   ├─ AWS_ENDPOINT_URL_BEDROCK_RUNTIME → bridge → Claude API (model calls)
> L14:   │                                            → Ollama, primary then fallback (embeddings)

## 星数曲线

```mermaid
xychart-beta
    title "AugustusW/codekb-local-bridge 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `aaffaa8105e9` · [字段定义](../../DATASET.md)*
