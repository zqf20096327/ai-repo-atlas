# rudrankriyam/Foundation-Models-Framework-CLI

⭐ 67 · Swift · MIT · 推送 2026-12-24 · [GitHub](https://github.com/rudrankriyam/Foundation-Models-Framework-CLI) · [官网](https://github.com/rudrankriyam/Foundation-Models-Framework-CLI) · 个人维护

**终端操作 Apple Foundation Models 框架的开发者 CLI**

`afm` 是一个 Swift 编写的独立命令行工具，依赖 FoundationModelsKit，让开发者在终端、脚本和 agent 工作流中使用 Apple 的 Foundation Models 框架。功能包括检查运行时与 PCC 配额可用性、发送与流式接收提示、token 计数与预算控制、结构化 schema 输出、文件型工具校验、提示回归测试（YAML 用例、junit 输出）以及跨 macOS 版本的 drift 对比（Fisher 精确检验）。要求 macOS 26+、Swift 6.2+、Apple Silicon 及 Apple Intelligence 才能真机运行；无法真机执行时仍可做 dry run、token 估算等离线操作。`afm serve` 与 `afm bridge` 已在 0.2.0 后移除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提示回归测试与 drift 对比：统计 macOS 更新前后的模型行为变化
- newline-delimited JSON 流式输出，供脚本与 agent 在生成期间消费
- token 计数含出处标注（精确 tokenizer 计数 vs 估算）与预算退出码控制
- schema 结构化输出与文件型工具的检查、校验、调用

## 适用场景

- macOS 升级前后对比提示在端侧模型上的表现变化
- 在 CI 中用 JSON 输出与退出码把提示测试接入流水线
- 写脚本时先做 token 预算检查再发送请求
- 为 agent 工作流提供可脚本化的模型调用接口

## 场景标签

 · 领域:开发者工具/模型接入

## 证据(README 行号)

> L3: `afm` is a Swift command-line tool for working with Apple's Foundation Models framework from the terminal, scripts, 
> L5: Use it to check runtime availability, try prompts, stream responses, count tokens, run structured-output flows, vali
> L9: Apple's native `fm` tool remains the system-owned interface. `afm` complements it with scriptable JSON output, file-

## 星数曲线

```mermaid
xychart-beta
    title "rudrankriyam/Foundation-Models-Framework-CLI 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 66 --> 68
    line [67, 67]
```

2026-11-25 67 → 2026-12-24 67（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d2f3423e9d98` · [字段定义](../../DATASET.md)*
