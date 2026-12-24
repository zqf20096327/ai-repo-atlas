# daytona/clients

⭐ 18 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/daytona/clients) · [官网](https://daytona.io) · 组织维护

**Daytona 沙箱基础设施的官方 SDK 与 CLI 客户端库**

Daytona V2 的官方客户端仓库，包含 Python/TypeScript/Go 三种 SDK 与 Go 编写的 daytona CLI，通过 API 暴露沙箱的进程、文件、Git、代码执行、端口与 computer-use 等资源。关键机制包括可序列化的无凭据句柄以支持多 worker 重连（面向 RL rollouts）、可共享卷、可恢复的日志流与 SSE 文件监听、预签名文件传输链接、网络策略与密钥附件的 compare-and-swap 写入、进程退出动作。验证方式为各子目录内的 pytest/npm test/go test 套件，端到端测试需设置 DAYTONA_API_KEY 指向 Daytona 部署。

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

- Python/TypeScript/Go 三语言 SDK 共享同一 OpenAPI 契约
- 可序列化 sandbox 句柄支持跨 worker 重连，面向 RL rollouts 场景
- SSE 支持的文件监听、可恢复日志流与预签名传输链接
- 网络策略、密钥附件等写入采用 If-Match compare-and-swap

## 适用场景

- 为 AI agent 提供沙箱中的代码执行环境
- 在多个 worker 之间分发并重连 RL rollout 任务
- 通过 CLI 或 SDK 管理沙箱的卷、密钥与网络策略

## 场景标签

 · 领域:AI 基础设施/开发工具

## 证据(README 行号)

> L1: # Daytona SDKs — V2 (TypeScript + Python + Go)
> L8: The SDKs expose Daytona's API through resource handles and namespaces for
> L30:  process reconnects with `sandbox.process.connect(...)` — built for RL

## 星数曲线

```mermaid
xychart-beta
    title "daytona/clients 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-24"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-25 17 → 2026-12-24 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `78ee5104cb55` · [字段定义](../../DATASET.md)*
