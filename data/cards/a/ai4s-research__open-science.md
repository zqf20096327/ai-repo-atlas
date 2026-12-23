# ai4s-research/open-science

⭐ 2,158 · TypeScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/ai4s-research/open-science) · [官网](https://openedscience.com/) · 组织维护 · 中文 README

**本地优先的桌面 AI 科研工作台，可替代 Claude Science**

基于 Tauri + React 的开源桌面应用，面向科研人员，将 agent、笔记本、文件、图表、报告与运行记录整合进一个可审计的本地工作流。内捆绑 OpenCode 运行时，模型可替换；技能包覆盖探索→文献综述→实验→写论文全流程，每阶段产出可检查的工件并保留溯源链接。支持 SSH/Slurm/Modal 远程执行、浏览器控制、无头服务器模式与手机远程访问。数据默认留存本地，不出机器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 捆绑 OpenCode sidecar，模型无关、providers/skills/MCP 均可插拔
- 四段式科研 agent 技能链（探索→综述→实验→写论文），每阶段产出真实工件
- 本地优先：会话、数据、溯源、运行记录均在本地文件夹，默认不出机器
- 支持 ACP 双向互操作（可运行 Codex/Gemini CLI/Claude Code，也可被 Zed/JetBrains/Neovim 驱动）

## 适用场景

- 端到端跑通从选题到论文的科研流程，保留可审计溯源
- 在 SSH/Slurm 集群或 Modal 上提交并跟踪实验任务
- 让 agent 通过本机 Chrome 读取实时网页并生成图表与 CSV
- 在服务器无显示环境下用 osd server 运行同一工作台

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: **Local-first, model-agnostic AI research workbench for macOS, Windows & Linux.**
> L49: - **Autonomous research agents** — the bundled `ai4s-agent` chains specialist skills
> L57: - **Model-agnostic runtime** — the UI talks through `packages/sdk` to a bundled,

## 星数曲线

```mermaid
xychart-beta
    title "ai4s-research/open-science 星数(近 20 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2120 --> 2172
    line [2124, 2128, 2136, 2138, 2140, 2142, 2143, 2147, 2150, 2152, 2157, 2162, 2163, 2166, 2168, 2146, 2149, 2152, 2155, 2158]
```

2026-11-24 2,124 → 2026-12-23 2,158（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `2119f0786905` · [字段定义](../../DATASET.md)*
