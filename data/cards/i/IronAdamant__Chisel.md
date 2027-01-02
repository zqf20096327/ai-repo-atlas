# IronAdamant/Chisel

⭐ 11 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/IronAdamant/Chisel) · [官网](https://github.com/IronAdamant/Chisel) · 个人维护

**为 AI 编码 agent 提供测试影响分析与代码情报的 MCP 工具**

用单个零依赖 Rust 二进制实现：扫描代码与测试构建调用图，挖掘 git 历史得到 churn、耦合与作者信息，回答编辑后应跑哪些测试、哪些文件有风险、谁维护这段代码。通过 MCP（Claude Code、Cursor、Windsurf、Cline）或 JSON CLI 调用，提供 15 个 MCP 工具并可按组开关；支持后台任务、git worktree 与 Claude Code 钩子捕获测试失败形成 issue。需要本地安装 git，无第三方 crate。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编辑后判断应运行哪些测试，基于调用图与 git 历史
- 15 个 MCP 工具按组开关以减少上下文占用
- 测试失败自动去重成 issue，含嫌疑代码排序与自动关闭
- 内置提取器支持 Python/JS/TS/Go/Rust/Java 等 12 种语言的函数与测试识别

## 适用场景

- 让 Claude Code/Cursor 等 agent 在每次编辑后只跑相关测试
- 查看代码的风险分布、测试缺口与维护者归属
- 记录并追踪 agent 测试运行的失败与修复历史

## 场景标签

 · 领域:开发工具/软件工程

## 证据(README 行号)

> L3: Test impact analysis and code intelligence for AI coding agents. One std-only Rust binary, no crates, MIT licensed.
> L5: After an edit, an agent asks Chisel **which tests to run**, **which files are risky**, and **who knows this code**. 

## 星数曲线

```mermaid
xychart-beta
    title "IronAdamant/Chisel 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-04 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `486a18c69c66` · [字段定义](../../DATASET.md)*
