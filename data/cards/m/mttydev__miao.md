# mttydev/miao

⭐ 517 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/mttydev/miao) · [官网](https://mtty.dev/miao) · 个人维护 · 中文 README

**终端里的开源 AI 编码代理：用你自选的模型完成任务**

以 Rust 编写的终端 TUI AI 代理，用用户自选的模型提供商执行写代码、检索资料、管理文件、自动化任务；核心工程点包括上下文效率（Context Epochs、剪枝与压缩调优）、持久化会话（列出/重开/fork/导出）、子代理协作与会话间消息、每轮 token 用量与成本估算、opt-in 自治循环与多轴预算控制。支持 MCP 服务器、LSP 诊断、浏览器 UI 与 HTTP 接口。macOS/Linux 用 bash 脚本安装，Windows 用 PowerShell；Windows 终端渲染仍在验证，二进制未签名。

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

- 一个界面使用多个模型提供商，会话内切换模型，可按代理配置专属模型与权限
- 持久化事件会话：列表、重开、fork、导出，崩溃后需显式恢复
- 每轮用量、估算成本、首 token 时间与 prompt 缓存遥测
- 本地/远程 MCP 服务器、LSP 诊断、Rust 加速器与组件基准数据

## 适用场景

- 在终端里让代理定位并修复失败的测试后解释 diff
- 长任务中途中插入新需求而不中断当前工作
- 同一套工具下对比不同模型的表现与费用
- 把 Scoped 任务委派给子代理并保留独立会话

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L11: **miao is an open-source AI agent that works with you in the terminal.** Use the models you choose to write code, r
> L37: Use multiple providers in one interface, switch models within a session, and configure specialist agents with their

## 星数曲线

```mermaid
xychart-beta
    title "mttydev/miao 星数(近 16 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 0 --> 566
    line [22, 86, 98, 128, 137, 180, 232, 275, 333, 393, 414, 458, 487, 497, 508, 517]
```

2026-11-26 22 → 2026-12-14 517（+495）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `670f4069bfaa` · [字段定义](../../DATASET.md)*
