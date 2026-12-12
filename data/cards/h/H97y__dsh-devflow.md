# H97y/dsh-devflow

⭐ 10 · TypeScript · MIT · 推送 2026-08-17 · [GitHub](https://github.com/H97y/dsh-devflow) · 个人维护 · 中文 README

**DeepSeek Harness 的自动开发流水线插件：需求池到合并报告全流程**

以插件形式挂载到 DeepSeek Harness 的自动开发流水线：需求池批量精炼（含规模评估）→ 择优 → 设计 → 计划 → 评审修订循环（≤3 轮）→ 按需求规模路由工作区或 worktree 实施 → 代码评审 → Web 验证 → 合并回 main → 生成开发报告。所有阶段可各自指定模型（候选列表读取 harness 已配置模型，插件不管理 API key），可阻塞决策默认由模型自动决定，需人工拍板的进入等待队列，页面作答后续跑；状态持久化于项目内 .devflow/ 目录。工具阶段由会话泵或自动泵（独立 agent 会话）执行，沙箱权限钉死为项目根写入。支持 npm 一条命令安装或源码 link 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 9 个阶段的流水线，每阶段可单独指定模型并支持回退与漂移标记
- 自动泵以独立 agent 会话逐任务派发，提问与审批路由到 Web 界面
- 按项目隔离的需求池与状态，零配置自动发现项目目录，多项目并行
- 泵代理沙箱钉死为 workspace-write @ 项目根的安全边界

## 适用场景

- 把一句粗浅需求投入需求池，自动走完精炼到合并的开发流程
- 在 DeepSeek Harness 里并行推进多个项目的开发任务
- 需要人工拍板的节点在 Web 界面作答后流水线自动续跑

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: DeepSeek Harness 的自动开发流水线插件：需求池 → LLM 批量精炼（含规模评估）→ 择优 →
> L125: playwright、git）。默认由「会话泵」执行：在任意会话里让模型循环调用 `devflow`
> L183: （`next` / `report`）由会话泵调用以执行 implement / fix-code / verify / merge

## 星数曲线

```mermaid
xychart-beta
    title "H97y/dsh-devflow 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-09 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `1cc109df1143` · [字段定义](../../DATASET.md)*
