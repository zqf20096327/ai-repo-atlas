# aws-samples/sample-connector-for-bedrock

⭐ 104 · TypeScript · MIT-0 · 推送 2026-11-18 · [GitHub](https://github.com/aws-samples/sample-connector-for-bedrock) · [官网](https://aws-samples.github.io/sample-connector-for-bedrock/) · 组织维护

**面向 AWS 用户的 Bedrock API 转发与虚拟密钥管理工具**

AWS 示例仓库提供的 API 转发工具，将请求转发到 Amazon Bedrock 及其他生成式 AI 服务，并支持 OpenAI/Anthropic 兼容客户端接入。提供虚拟 API 密钥管理、按调用记录成本、月度配额与余额控制、模型后端定义与分组绑定，兼容 Sagemaker LMI 部署模型与 Ollama 等自定义模型。通过 CloudFormation/ECS Fargate/Lambda 部署，提供 Docker 镜像，另含可选的浏览器版 Claude Code。成本计算不能作为 AWS 计费依据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT-0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容可自定义 Host 与 API Key 的 OpenAI/Anthropic 客户端
- 虚拟 API 密钥：普通用户与管理员分级，月度配额与余额控制
- 记录每次调用成本并汇总总成本
- 支持 Bedrock 全部模型、Sagemaker LMI 与 Ollama 等自定义模型

## 适用场景

- 为团队发放带配额控制的 API 密钥接入 Bedrock
- 统一管理多个模型后端并绑定到用户组
- 追踪并控制生成式 AI 调用成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: This is a Bedrock (and other generative AI tools from AWS) API forwarding tool that can issue virtual keys, log chat
> L5: It is compatible with any OPENAI client or Anthropic client that can define Host and API Key.
> L40: - Create API keys. Keys can be created for regular users and administrators. Regular users can chat, while administ

## 星数曲线

```mermaid
xychart-beta
    title "aws-samples/sample-connector-for-bedrock 星数(近 2 点)"
    x-axis ["2026-10-28", "2026-11-30"]
    y-axis "stars" 103 --> 105
    line [104, 104]
```

2026-10-28 104 → 2026-11-30 104（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `7eddf5c27c65` · [字段定义](../../DATASET.md)*
