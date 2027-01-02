# aipoch/open-science

⭐ 4,629 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/aipoch/open-science) · [官网](https://aipoch.com/open-science) · 组织维护 · 中文 README

**本地优先的科研 AI 工作台：可追溯、可分享的研究记录**

面向科研人员的桌面应用（macOS/Windows/Linux），以项目-会话方式组织研究任务：挂载文件、选择模型与审批模式后由 agent 执行 Python/R 计算，结果可在 Provenance 中回溯证据。研究可导出为 .science 包（含对话分支、文件版本与验证记录，接收方可只读查阅并 Fork）或 Research Film 演示（HTML 播放器/MP4）。通过 MCP 提供 Core/Research/Literature 三组服务器，供外部 agent 客户端接入；模型后端由用户自选配置。桌面安装包之外还提供独立 CLI 与 Web UI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- .science 研究包导出与只读导入，含验证记录与 Fork 续作
- MCP 三组服务器（Core/Research/Literature）供外部 agent 接入
- Python/R 执行与 Provenance 证据回溯
- Research Film 生成，支持本地语音旁白与语音服务朗读

## 适用场景

- 把可复现的研究过程打包分享给合作者审查证据
- 在本地用自选模型后端跑带审批的科研 agent 任务
- 让已有的 agent 客户端通过 MCP 操作 Open-Science 的研究能力
- 将完成的会话生成演示视频用于汇报

## 场景标签

`科研工具` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  AIPOCH Open-Science is a local-first open-source AI research workbench for reproducible science, with flexible mode
> L129: 2. Attach files, select a model and approval mode, then send the task. Use `@` to reference project files or `/` t

## 星数曲线

```mermaid
xychart-beta
    title "aipoch/open-science 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3768 --> 5772
    line [5605, 5529, 5533, 5035, 5036, 5042, 4961, 4962, 4964, 4970, 4582, 4586, 4080, 4083, 4042, 4050, 4115, 4137, 4158, 3935, 3960, 4018, 4094, 4383, 4504, 4504]
```

2026-12-03 5,605 → 2027-01-02 4,504（-1,101）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `1364604002e1` · [字段定义](../../DATASET.md)*
