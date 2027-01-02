# seehiong/anything-acp

⭐ 13 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/seehiong/anything-acp) · [官网](https://seehiong.github.io/anything-acp/) · 个人维护

**给 UE/Zed 等 ACP 客户端接入任意 LLM 的零依赖桥接器**

零外部依赖（纯 Python 3.10+ 标准库）的 Agent Client Protocol 桥接器与 MCP 客户端，将 ACP 兼容应用（Unreal Engine 5.9 Unreal Assistant、Zed、JetBrains 等）连接到本地与云端 LLM 提供方。关键机制：config.json 多 profile 中途切换模型、流式输出、指数退避重试与请求限速、MCP 工具调用、会话录制/导出/零 LLM 回放、只读 schema 缓存与错误触发回溯。限制：Hanzo zen7-coder 在长请求时流被关闭，建议用 zen7-flash。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零外部依赖，纯 Python 标准库实现
- 多 profile 切换，/model 中途换模型保留会话与 MCP 工具
- 会话录制→导出 recipe→HTML 检查器→零 LLM 回放
- 只读 MCP schema 缓存与错误触发的历史成功调用回溯

## 适用场景

- 让 UE5.9 Unreal Assistant 或 Zed 接本地 Ollama 模型
- 在 ACP 客户端中通过 OpenAI 兼容端点使用多家云模型
- 录制带 MCP 工具调用的构建过程并离线回放以省 token

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: A zero-dependency, provider-agnostic **Agent Client Protocol (ACP)** bridge that connects ACP-compatible application
> L13: - **Zero external dependencies** — pure Python 3.10+ standard library

## 星数曲线

```mermaid
xychart-beta
    title "seehiong/anything-acp 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 14
    line [3, 13, 13]
```

2026-12-31 3 → 2027-01-02 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `05cf60159f64` · [字段定义](../../DATASET.md)*
