# cv/pit

⭐ 24 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/cv/pit) · [官网](https://github.com/cv/pit/tree/main/docs/case_study) · 个人维护

**为 Pi 编码 agent 提供单一类型化 TypeScript 工具的扩展**

Pit 是 Pi 编码 agent 的扩展：将内置编码工具替换为单个 typescript 工具，agent 在一次调用中读取文件、运行命令并处理结果，调用在 QuickJS 沙箱中执行，仅通过显式请求的宿主函数访问文件、网络与进程，运行前做类型检查。有用调用可保存为可复用函数，跨会话或项目共享。需要 Node 22.19+，仅支持其锁定的 Pi 版本（当前 1.10.0），扩展以用户权限运行宿主函数。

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

- 将多个编码工具合并为单次类型化 TypeScript 调用，支持并行操作
- 每次调用在全新 QuickJS 沙箱中执行，无直接文件/网络/进程访问
- 调用运行前类型检查，仅返回值进入模型上下文
- 可保存函数复用，并可通过 pi-durable 宿主（如 pi-action）加载

## 适用场景

- 让编码 agent 在一次调用中完成读文件、查 Git 状态并汇总结果
- 减少 agent 与宿主之间的往返调用并压缩上下文
- 把常用工作流保存为函数在项目间复用
- 在 pi-action 等 pi-durable 宿主中运行同一工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Pit is an extension for the Pi coding agent. It replaces Pi's built-in coding tools with a single `typescript` tool,
> L20: - **Sandboxed execution.** Each call runs in a fresh QuickJS sandbox with no direct access to files, the network, o

## 星数曲线

```mermaid
xychart-beta
    title "cv/pit 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-22", "2026-12-23"]
    y-axis "stars" 19 --> 25
    line [20, 21, 22, 23, 24, 24]
```

2026-11-24 20 → 2026-12-23 24（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c88cf8ecca8b` · [字段定义](../../DATASET.md)*
