# antinet-ai/localnet

⭐ 7 · Zig · MIT · 推送 2026-12-15 · [GitHub](https://github.com/antinet-ai/localnet) · [官网](https://antinet.co) · 个人维护

**Apple Silicon 上的 Zig 推理引擎，经 Metal 跑 GPU 并供 OpenAI 兼容 API**

面向 Apple Silicon Mac 的本地推理引擎，用 Zig 编写：加载模型后在 Mac GPU 上经 Metal 运行，并提供 OpenAI 兼容的 HTTP 端点（127.0.0.1:8080/v1）。安装脚本校验 SHA-256，发布物签名公证。内置模型清单含两个土耳其语/英语聊天模型，也可拉取任意 GGUF 文件或指定本地路径。源码构建需 Xcode 及 Metal Toolchain 和 Zig 0.17.0；仓库含 MLX 参考引擎、基准与一致性检查工具、Grafana 监控面板与威胁模型文档，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Zig 实现的推理引擎，经 Metal 在 Apple Silicon GPU 上运行模型
- 提供 OpenAI 兼容 HTTP 端点与 pull/chat/serve/models 命令
- 支持任意 GGUF 文件（owner/repo:Q4_K_M 或本地路径）
- 仓库含 Metal GPU 内核、MLX 参考引擎、基准/一致性检查与 Grafana 监控

## 适用场景

- 在 Apple Silicon Mac 上本地运行并对话/拉取 GGUF 模型
- 为本地模型启动 OpenAI 兼容 API 服务
- 在 Apple M 系列 GPU 上做推理基准与一致性检查

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Localnet is an inference engine for Apple Silicon Mac, It loads a model, runs it on the Mac's GPU through Metal and 
> L31: `lnet run tigin` does the same. To serve it as an OpenAI-compatible API at `http://127.0.0.1:8080/v1`:

## 星数曲线

```mermaid
xychart-beta
    title "antinet-ai/localnet 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-30 7 → 2027-01-01 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ee7b68518287` · [字段定义](../../DATASET.md)*
