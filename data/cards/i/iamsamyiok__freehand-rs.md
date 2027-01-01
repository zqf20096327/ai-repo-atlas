# iamsamyiok/freehand-rs

⭐ 3 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/iamsamyiok/freehand-rs) · 个人维护 · 中文 README

**极简 Rust 编程智能体：单工具+模型自管理上下文，免费 API 可用**

将微软 FreeHand（arXiv:2612.02442）'模型自管理'理念移植为独立 Rust 二进制的编程 agent：仅保留一个循环与小工具集（shell/读写文件/grep/子任务），上下文转录文件由模型自行编辑压缩。面向想在免费 API 配额上运行编程任务的开发者，提供多 provider 路由池、85% 阈值压缩、危险命令审批门、MCP 客户端、ctl 守护进程控制平面与 JSONL 事件流。v0.6.0 起内置火山引擎 doubao 提供商槽位；Windows/macOS/Linux 均有分发渠道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单工具内核 + 模型自管理上下文（转录文件由模型编辑/收缩/重组）
- 多 provider 路由池：优先级、熔断、日预算、成功率自学习排序
- ctl 控制平面：本地守护进程、崩溃安全队列、进程树级取消、墙钟预算
- 6 MB 单二进制，可完全在免费 API 配额上运行

## 适用场景

- 在免费 LLM 配额下让 agent 自动完成编码任务
- 用脚本/其他 agent 通过 ctl JSON 接口异步驱动编码任务
- 以最小框架验证'模型自管理上下文'的 agent 设计思路

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A minimal Rust coding agent harness — one tool + model-managed context. Faithful Rust rewrite & engineering extensio
> L45: - **Minimal kernel** — one loop + a small toolset (shell / read_file / write_file / edit_file / grep / subtask); ev
> L121: - **Upstream idea**: this project is an independent **Rust rewrite + engineering extension** of microsoft/FreeHand

## 星数曲线

```mermaid
xychart-beta
    title "iamsamyiok/freehand-rs 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `57a83881ce20` · [字段定义](../../DATASET.md)*
