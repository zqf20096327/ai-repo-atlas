# kujolang/kujo

⭐ 38 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/kujolang/kujo) · [官网](https://kujolang.ai) · 组织维护

**面向本地优先自动化与 AI 原生软件的编程语言及运行时**

Kujo 是一门由 Rust 实现运行时的编程语言，面向本地优先自动化、AI 原生软件与应用脚本。默认以字节码 VM 执行 `kujo run`，保留解释器用于兼容与调试，开发构建含实验性 JIT 与 AOT。内置 AI 运行时机制：请求哈希、离线 record/replay cassette、流式回调、多模态消息、token 估算、密钥遮蔽、JSON Schema 校验与向量数学；provider 路由、RAG、agent 框架留给包生态。提供 Kennel 包管理器、格式化/lint/测试/LSP 等工具链，支持 Linux/macOS/Windows 预编译二进制，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 ai_chat/ai_stream_chat/ai_embedding/ai_tool_loop 等共享契约的 AI 接口
- 无需凭证的请求哈希与离线 replay cassette（KUJO_AI_REPLAY）
- Kennel 包管理器与官方包注册表，公共包读取无需账号
- 能力控制安全模型：--untrusted 配合 --allow-ai/--allow-fs-read 最小授权

## 适用场景

- 用脚本接入 AI 请求并可离线回放测试
- 在共享机器上以最小权限运行不信任的 AI 脚本
- 构建需要本地优先的自动化与应用程序

## 场景标签

 · 领域:编程语言/开发工具

## 证据(README 行号)

> L7: Kujo is a programming language for local-first automation, AI-native software,
> L128: Core AI-native runtime mechanisms are implemented for deterministic request hashing, offline record/replay cassett

## 星数曲线

```mermaid
xychart-beta
    title "kujolang/kujo 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 14 --> 40
    line [16, 27, 35, 38]
```

2026-12-24 16 → 2026-12-27 38（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `b60b09402a6b` · [字段定义](../../DATASET.md)*
