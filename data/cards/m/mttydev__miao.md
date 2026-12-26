# mttydev/miao

⭐ 540 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/mttydev/miao) · [官网](https://mtty.dev/miao) · 个人维护 · 中文 README

**终端里的开源 AI 编码代理：自带模型选择与成本可见**

用 Rust 重写引擎、TUI 与 CLI 的终端 AI 代理（衍生自 opencode），支持在会话内切换多个模型提供商、配置专属子代理（各自的模型与权限）、持久化会话（列表/重开/分叉/导出）、任务中途插入输入与排队提示。提供每轮用量与估算成本、prompt-cache 遥测、Context Epochs 缓存前缀保留、opt-in 自主循环与预算上限（成本/轮数/时长）。支持 MCP 服务器、LSP 诊断、HTTP 服务器与浏览器 UI；可与 mtty 终端组成集成工作区。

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

- 单界面接入多模型提供商，会话内切换模型与子代理专属模型
- 持久化会话：列表、重开、分叉、导出，事件化历史
- 每轮用量、估算成本、TTFT 与 prompt-cache 遥测
- 本地/远程 MCP 服务器、LSP、skills 与插件接入

## 适用场景

- 在终端里让 AI 代理定位并修复失败测试并解释 diff
- 长任务执行中随时补充约束而不中断当前工作
- 对比不同模型在同类任务上的表现
- 跨设备远程控制正在运行的代理会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: **miao is an open-source AI agent that works with you in the terminal.** Use the models you choose to write code, r
> L39: Use multiple providers in one interface, switch models within a session, and configure specialist agents with their
> L69: |Connect your own tools|Local and remote MCP servers, custom commands, skills, and plugins|

## 星数曲线

```mermaid
xychart-beta
    title "mttydev/miao 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 41 --> 585
    line [86, 98, 128, 137, 180, 232, 275, 333, 393, 414, 458, 487, 497, 508, 517, 523, 514, 515, 519, 528, 534, 535, 537, 538, 539, 540, 540]
```

2026-11-27 86 → 2026-12-26 540（+454）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `5c501e51214c` · [字段定义](../../DATASET.md)*
