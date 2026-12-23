# wavect/semaprax

⭐ 26 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/wavect/semaprax) · [官网](https://wavect.io/semaprax/) · 组织维护

**面向 LLM 与编程代理的 AI 原生编程语言及编译器**

由 Wavect GmbH 开发的开源系统编程语言：源码为 .spx 文件，编译器生成语义程序图，供编码代理追踪调用方、检查契约并针对特定修订版提出修改；语义补丁在应用前校验基准修订与语义约束。函数通过 @id 获得稳定身份，支持 requires/ensures 契约。程序可经解释器运行，支持的程序可编译为本地代码或 WebAssembly。无需 AI 模型或 API key 即可编写、检查和运行普通程序；每项能力均附带明确的实现边界说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 编译器暴露语义程序图，供代理追溯调用方与契约
- 函数 @id 稳定身份与修订校验，拒绝过期补丁
- 支持的程序编译为本地代码或 WebAssembly
- 源码定义的类型化 Agent 运行时，模型提议与确定性授权分离

## 适用场景

- 让编码代理对代码库做带修订校验的语义重命名
- 在多模块重名场景下确认哪些调用会被修改
- 以类型化提案-授权流程运行 AI 代理程序

## 场景标签

 · 领域:编程语言/开发者工具

## 证据(README 行号)

> L3: ## An AI-native programming language for LLMs and AI coding agents
> L7: Coding agents use a compiler-generated semantic program graph to trace callers,
> L180: For tool builders, the repository includes MCP-connected review/publication

## 星数曲线

```mermaid
xychart-beta
    title "wavect/semaprax 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-12-21 25 → 2026-12-23 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c087b47ecca4` · [字段定义](../../DATASET.md)*
