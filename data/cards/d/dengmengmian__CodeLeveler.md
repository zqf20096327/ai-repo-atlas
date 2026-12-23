# dengmengmian/CodeLeveler

⭐ 141 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/dengmengmian/CodeLeveler) · 个人维护 · 中文 README

**在本地仓库工作的编程 agent CLI：读取代码、修改文件、运行测试**

CodeLeveler 是运行在用户本地工作区的编程 agent，读取代码、编辑文件并运行测试，用户可在终端检查工具输出与 diff，支持会话恢复、直接从 CLI 执行任务，以及带验收标准的 /goal 目标运行。模型接入采用可配置 provider（OpenAI 兼容接口），会话记录留在本地。权限分 Auto/Restricted/Full 三档。安装覆盖 macOS（Apple Silicon/Intel）、Linux x86_64 与 Windows x86_64，安装包带 SHA-256 校验；Linux 受限命令依赖 bubblewrap。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地仓库内执行读代码/改文件/跑测试，产出可审查的变更
- 三档权限模式（Auto/Restricted/Full）与本地会话记录
- 会话恢复（resume）与 CLI 直接运行任务（leveler run）
- 支持 OpenAI 兼容接口的多 provider 配置

## 适用场景

- 让 agent 在项目里定位并修复失败的测试
- 在终端里交互式检查和编辑项目代码
- 中断后恢复之前的任务会话继续工作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: CodeLeveler reads code, edits files, and runs tests in your local workspace. Inspect tool output and diffs in the te
> L12: CodeLeveler pursues four long-term qualities together: **reliability** (execution, state, persistence and delivery 
> L50: |Task|Entry point|

## 星数曲线

```mermaid
xychart-beta
    title "dengmengmian/CodeLeveler 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-16", "2026-12-20", "2026-12-23"]
    y-axis "stars" 139 --> 165
    line [163, 162, 150, 141, 141]
```

2026-11-24 163 → 2026-12-23 141（-22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `cc691bebafae` · [字段定义](../../DATASET.md)*
