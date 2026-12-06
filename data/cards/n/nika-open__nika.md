# nika-open/nika

⭐ 103 · Rust · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/nika-open/nika) · [官网](https://nika.sh) · 组织维护

**把重复 AI 工作固化成可检查、可验证工作流文件的开发者工具**

Nika 将口头描述的重复 AI 任务编译为可读的 .nika 工作流文件。运行前 nika check 静态检查：不调用模型即报告工作流的步骤、所用模型与工具、访问范围与成本上限，并检测'致命三要素'（读私有数据+不可信输入+外发）并要求人工确认门。运行时可选用本地或 API 模型，每次运行留下哈希链记录可用 nika trace verify 验证。提供 Rust 单二进制 CLI/TUI、TypeScript SDK、容器镜像与 nika serve。AGPL-3.0，本地优先。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行前静态检查：不调模型即输出成本上限并拒绝超预算运行
- 检测 lethal trifecta 组合并强制人工确认门（NIKA-SEC-009）
- 哈希链运行记录 trace verify，可定位被篡改的字节
- 多模型选择：Ollama/llama.cpp/LM Studio/vLLM 本地引擎及 API 提供商

## 适用场景

- 把每周从会议纪要提取行动项的重复任务固化为可复用工作流
- CI 中运行带人工审批门的工作流，无人时安全暂停
- 本地模型上运行工作流，数据不出机器
- 审计 AI 运行记录，验证每步未被篡改

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L35: tamper-evident record you can verify. One Rust binary with a terminal
> L296: `/intelligence` changes it. Other API providers and local engines

## 星数曲线

```mermaid
xychart-beta
    title "nika-open/nika 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-12-05", "2026-12-06"]
    y-axis "stars" 99 --> 104
    line [100, 101, 103, 103]
```

2026-11-21 100 → 2026-12-06 103（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `dfe8fd6f984c` · [字段定义](../../DATASET.md)*
