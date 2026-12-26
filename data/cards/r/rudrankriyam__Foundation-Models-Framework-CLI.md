# rudrankriyam/Foundation-Models-Framework-CLI

⭐ 67 · Swift · MIT · 推送 2026-12-24 · [GitHub](https://github.com/rudrankriyam/Foundation-Models-Framework-CLI) · [官网](https://github.com/rudrankriyam/Foundation-Models-Framework-CLI) · 个人维护

**面向开发者的 Apple Foundation Models 终端 CLI 工具**

Swift 编写的命令行工具 afm，用于在终端、脚本和 agent 工作流中操作 Apple 的 Foundation Models 框架：检查运行时与 PCC 可用性、发送与流式输出提示、统计 token、运行结构化输出、验证文件工具、批量测试提示词并对比 macOS 更新前后的结果漂移（Fisher 精确检验）。默认交互输出文本、管道/CI 输出 JSON。限制：需 macOS 26+ 与 Apple Silicon，PCC 仅报告可用性不能直接运行；0.2.0 起移除 serve 与 bridge 子命令。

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

- 运行时可用性、配额与模型状态检查（on-device/PCC）
- 提示词批量测试与 macOS 升级前后的 drift 漂移对比
- token 计数与 --max-input-tokens 预算退出码机制
- 文件化 schema 与 tool 的检查、验证与调用

## 适用场景

- 在脚本和 CI 中以 JSON 方式调用设备端模型
- macOS 更新前后对比提示词表现是否漂移
- 发送请求前校验 token 预算与 schema/工具定义

## 场景标签

 · 领域:开发者工具/LLM 接入

## 证据(README 行号)

> L3: `afm` is a Swift command-line tool for working with Apple's Foundation Models framework from the terminal, scripts, 
> L7: The CLI is a standalone package. It depends on FoundationModelsKit for the core Foundation Models helpers.

## 星数曲线

```mermaid
xychart-beta
    title "rudrankriyam/Foundation-Models-Framework-CLI 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 66 --> 68
    line [67, 67]
```

2026-11-27 67 → 2026-12-26 67（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `21629941bf62` · [字段定义](../../DATASET.md)*
