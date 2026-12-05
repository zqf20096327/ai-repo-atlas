# mttydev/miao

⭐ 333 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/mttydev/miao) · [官网](https://mtty.dev/miao) · 个人维护 · 中文 README

**终端里的开源 AI 编程代理：自选模型、会话持久、成本可见**

miao 是运行在终端的 AI 代理，用用户自选的模型执行写代码、调研、文件管理与任务自动化。核心工程围绕模型之外的部分：上下文效率（Context Epochs、剪枝与压缩）、持久会话（列出/重开/fork/导出）、子代理协作与会话间消息、逐轮用量与成本遥测。长任务通过 opt-in 自主循环与预算（费用/tokens/轮次/时间）控制。支持本地与远程 MCP、LSP、HTTP server 与浏览器 UI。安装脚本支持 macOS/Linux/Windows；Windows 二进制未签名，终端渲染仍在验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 provider 单接口使用，会话内切换模型并按代理配置专属模型
- 持久会话：重开、fork、导出，事件驱动的历史记录
- 逐轮用量、成本估算与 prompt-cache 遥测，Context Epochs 保持缓存前缀可复用
- Rust 加速组件与公开的性能基准

## 适用场景

- 在终端里让 AI 代理定位并修复失败的测试
- 长任务中途追加约束而不打断当前工作
- 按费用/轮次/时间预算控制自主长任务
- 与 mtty 组成集成工作区，按面板查看代理状态

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: **miao is an open-source AI agent that works with you in the terminal.** Use the models you choose to write code, re
> L35: Use multiple providers in one interface, switch models within a session, and configure specialist agents with their
> L157: miao is pre-1.0. The V1 session runtime and its legacy `/session/*` routes have been removed, so every shipped cli

## 星数曲线

```mermaid
xychart-beta
    title "mttydev/miao 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 0 --> 364
    line [22, 86, 98, 128, 137, 180, 232, 275, 333]
```

2026-11-26 22 → 2026-12-05 333（+311）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c49d25053e4a` · [字段定义](../../DATASET.md)*
