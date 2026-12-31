# Mnstanchev/pi-codemode-kit

⭐ 4 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Mnstanchev/pi-codemode-kit) · 个人维护

**为 pi 编码代理提供 Code Mode 工具包，解决 MCP 上下文膨胀**

面向 pi 编码代理的工具包，实现 Code Mode（程序化工具调用）：代理写单个 JavaScript 脚本在 QuickJS 沙箱内链式调用 MCP 工具，仅返回值进入上下文，工具 schema 通过 searchTools()/describeTool() 按需发现。附带按脚本记账的节省台账、secret-guard 凭据阻断、run_saved_script 复用与诊断工具；安装脚本将 6 个扩展与 2 个技能复制到 ~/.pi/agent/，需 Node.js 运行时。README 明确单工具或单服务器场景延迟更差。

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

- QuickJS 沙箱（无网络/文件系统/定时器）内执行脚本，仅返回值进入模型上下文
- 按脚本 savings ledger 与 spend-report 记录 token、计费成本与缓存命中
- secret-guard 硬阻断用户级凭据存储的脚本访问
- 提供 10 个配方与 11 个预置脚本库，模式可移植到其他代理

## 适用场景

- 代理需要并行调用多个 MCP 服务器并汇总结果时减少上下文占用
- 为重复性批量任务保存参数化脚本直接调用
- 审计代理会话的实际 token 与计费成本

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Code Mode** (a.k.a. **programmatic tool calling**) fixes the **MCP context window problem**: instead of your agent
> L78: |`codemode` sandbox|pi built-in. Scripts wield the session's tools; permission gates apply per nested call|

## 星数曲线

```mermaid
xychart-beta
    title "Mnstanchev/pi-codemode-kit 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-22", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 5
    line [3, 4, 3, 4, 4]
```

2026-12-13 3 → 2026-12-31 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `e770dc0ae8ce` · [字段定义](../../DATASET.md)*
