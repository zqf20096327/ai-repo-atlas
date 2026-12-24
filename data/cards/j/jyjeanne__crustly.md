# jyjeanne/crustly

⭐ 30 · Rust · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/jyjeanne/crustly) · [官网](https://crates.io/crates/crustly) · 个人维护

**Rust 编写的终端 AI 编码助手，支持本地 LLM 隐私优先使用**

Crustly 是运行在终端里的 AI 编码助手，用户在 TUI 中以对话方式让模型读取、生成、编辑代码。内置 22 个工具（文件、shell、web、子代理、技能），带交互式权限审批与费用统计。针对本地小上下文模型重做代理循环：8K 窗口下的核心工具配置、上下文压缩、子代理回传、路由与后备。本地推理支持 LM Studio、Ollama 与进程内 llama.cpp（GGUF 直载、语法约束工具调用），v0.5.3 的 llama.cpp provider 声明尚未在真实模型上端到端验证。安装方式见文档（源码编译、二进制）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 22 个工具与子代理（explorer/implementer/reviewer 档位），带交互式权限审批
- 三种本地推理路径：OpenAI 兼容接口、原生 Ollama、进程内 llama.cpp 加载 GGUF
- 针对 8K 上下文的代理循环：工具裁剪、上下文压缩、路由与后备
- 语法约束解码生成合法工具调用；GPU 后端覆盖 CUDA/Metal/Vulkan/ROCm/OpenCL/MKL（可选 feature）

## 适用场景

- 在敏感代码上用本地模型做代码生成与重构，代码不出本机
- 终端工作流中用 /review 对当前 diff 做多轮自动代码审查
- 在低配或离线环境中用小上下文本地模型跑代理任务
- 用 /spec 做规格驱动开发并让代理直接执行任务清单

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3:  Crustly — AI coding assistant, built with Rust
> L53: |🏠 **Local LLM Support**|Run with LM Studio, Ollama or in-process llama.cpp; fits an 8K context window|100% private
> L206: native Ollama: `providers.llama_cpp` loads a `.gguf` file **directly into

## 星数曲线

```mermaid
xychart-beta
    title "jyjeanne/crustly 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 26 --> 31
    line [27, 28, 29, 30, 30]
```

2026-11-25 27 → 2026-12-24 30（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `dfc972a7442a` · [字段定义](../../DATASET.md)*
