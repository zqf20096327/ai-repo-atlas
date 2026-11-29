# rudrankriyam/Foundation-Models-Framework-CLI

⭐ 67 · Swift · MIT · 推送 2026-11-28 · [GitHub](https://github.com/rudrankriyam/Foundation-Models-Framework-CLI) · [官网](https://github.com/rudrankriyam/Foundation-Models-Framework-CLI) · 个人维护

**开发者用终端 CLI，接入 Apple 基础模型框架**

面向开发者的 Swift 命令行工具 afm，用于在终端、脚本、本地服务器与 agent 工作流中操作 Apple Foundation Models 框架。功能包括运行时可用性检查、提示词与流式响应、token 计数、结构化输出流程、工具校验、会话转录导出、本地 OpenAI 风格聊天端点服务，以及通过签名的 Foundation Lab 桥接使用 PCC。构建方式为源码编译，需要 macOS 26+ 与 Apple Silicon；无在线模型执行时仍支持文件工作流、schema 检查与请求校验。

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

- 提供 token 计数、结构化 schema 输出与文件式工具校验
- afm serve 暴露本地 OpenAI 风格聊天端点与浏览器工作台
- 通过 Foundation Lab 桥接在 agent 工作流中使用 PCC
- 管道输出自动切换 JSON，适配脚本与 CI

## 适用场景

- 在脚本和 CI 中以 JSON 形式调用设备端基础模型
- 为本地 agent（如 Cursor）提供聊天端点与运行状态面板
- 发送请求前校验工具与 schema 并估算 token 预算

## 场景标签

 · 领域:开发者工具/AI 接入

## 证据(README 行号)

> L3: `afm` is a Swift command-line tool for working with Apple's Foundation Models framework from the terminal, scripts, 
> L5: Use it to check runtime availability, try prompts, stream responses, count tokens, run structured-output flows, vali

## 星数曲线

```mermaid
xychart-beta
    title "rudrankriyam/Foundation-Models-Framework-CLI 星数(近 2 点)"
    x-axis ["2026-10-27", "2026-11-29"]
    y-axis "stars" 66 --> 68
    line [67, 67]
```

2026-10-27 67 → 2026-11-29 67（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `10ea5dac0323` · [字段定义](../../DATASET.md)*
