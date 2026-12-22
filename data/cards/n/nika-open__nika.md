# nika-open/nika

⭐ 104 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/nika-open/nika) · [官网](https://nika.sh) · 组织维护

**把重复 AI 工作固化为可检查、可验证的工作流文件的引擎**

Nika 将重复性 AI 工作写成 .nika 工作流文件：先由确定性编译器从自然语言生成，运行前用 nika check 静态检查用途、模型与工具、权限和成本上限（不调用模型），支持 lethal trifecta 风险拦截、人工审批门、预算拒绝启动；运行时可选本地或 API 模型，运行后生成哈希链记录并可用 nika trace verify 校验、可签名。提供 Rust 单二进制 CLI/TUI、TypeScript SDK 与 nika serve，Apache-2.0，限制包括仅作用于启动目录、Windows 需 WSL2。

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

- 运行前静态检查：权限、工具、成本上限，不调用模型
- lethal trifecta（私读+不可信入+外发）拦截并要求人工门
- 每次运行生成哈希链记录，trace verify 可逐行校验
- 单一 Rust 二进制 + TypeScript SDK，本地优先

## 适用场景

- 把每周例会提取行动项这类重复 AI 任务保存成工作流文件
- 在企业环境中限制工作流读取私有数据与外发行为的组合
- 用本地模型（如 Ollama）运行工作流，数据不出机器
- CI 中以预算上限和人工审批门控制自动化流程

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L35: tamper-evident record you can verify. One Rust binary with a terminal
> L296: `/intelligence` changes it. Other API providers and local engines
> L297: (Ollama, llama.cpp, LM Studio, vLLM) work too: `nika catalog` lists them.

## 星数曲线

```mermaid
xychart-beta
    title "nika-open/nika 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-05", "2026-12-18", "2026-12-20", "2026-12-22"]
    y-axis "stars" 99 --> 105
    line [100, 101, 103, 102, 103, 104]
```

2026-11-23 100 → 2026-12-22 104（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `16bd91a25ebc` · [字段定义](../../DATASET.md)*
