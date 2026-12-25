# daytona/clients

⭐ 18 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/daytona/clients) · [官网](https://daytona.io) · 组织维护

**Daytona 沙箱基础设施的官方 SDK 与 CLI 客户端库**

Daytona 平台的官方客户端仓库，包含 Python/TypeScript/Go 三套 SDK 与 Go 编写的 daytona CLI，通过资源句柄与命名空间暴露进程、文件、Git、代码执行、端口和 computer-use 等 API。核心机制包括：可序列化的沙箱句柄支持跨 worker 重连（面向 RL rollout 场景）、共享卷管理、可回放的日志与 SSE 流、预签名文件传输 URL、网络策略与密钥附件的 compare-and-swap 写入。验证依赖 uv/npm/go 工具链，端到端测试需配置 DAYTONA_API_KEY。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Python、TypeScript、Go 三语言 SDK 共享同一 OpenAPI 契约
- 沙箱句柄可序列化并在另一 worker 重连，适配 RL rollout 扇出场景
- 预签名文件传输 URL 支持到期轮换，有效期上限 7 天
- 网络策略与密钥附件采用 If-Match 全量替换写入

## 适用场景

- AI agent 生成的代码在隔离沙箱中执行
- 多个 worker 分担 RL rollout 并重连同一沙箱
- 为沙箱配置出站网络策略与密钥注入

## 场景标签

 · 领域:AI 基础设施/代码执行沙箱

## 证据(README 行号)

> L3: The Daytona V2 client libraries and the `daytona` CLI. Package names are
> L8: The SDKs expose Daytona's API through resource handles and namespaces for
> L9: processes, files, Git, code execution, ports and computer use.

## 星数曲线

```mermaid
xychart-beta
    title "daytona/clients 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-25"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-26 17 → 2026-12-25 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `76c792f9db7b` · [字段定义](../../DATASET.md)*
