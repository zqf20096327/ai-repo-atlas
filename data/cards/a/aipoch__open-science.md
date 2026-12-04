# aipoch/open-science

⭐ 5,529 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/aipoch/open-science) · [官网](https://aipoch.com/open-science) · 组织维护

**面向科研人员的本地优先 AI 研究工作台**

本地优先的开源桌面应用，面向科研与 agent 工作流：会话中可运行 Python/R Notebook、引用 Zotero 文献、生成图表并通过 Provenance 追溯文件版本的输入、代码与执行历史；结果可导出为可共享的 .science 研究包或英文配音的 Research Film。通过 MCP 暴露 Core/Research/Literature 三组服务器供外部 agent 接入，模型后端可配置任意 provider。提供桌面安装包、独立 CLI 与 npm 包，覆盖 macOS/Windows/Linux。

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

- .science 研究包与 Research Film 用于结果交接与追溯
- MCP 三组服务器（Core/Research/Literature）供外部 agent 连接
- Notebook 支持 Python/R 执行与 Provenance 溯源
- 提供桌面安装包、独立 CLI 与 npm 三种安装方式

## 适用场景

- 管理文献筛选、数据分析与结果复现的科研流程
- 把研究过程打包分享给同行复核证据
- 让自有 agent 通过 MCP 操作科研工作台
- 在本地环境运行可追溯的 Python/R 分析

## 场景标签

`数据分析` `科研工具` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L132: ### Connect your own agent through MCP
> L211: |Choose a model|Connect a supported provider or custom gateway, or use a supported Claude or Codex subscription. A

## 星数曲线

```mermaid
xychart-beta
    title "aipoch/open-science 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 5330 --> 5630
    line [5409, 5414, 5355, 5494, 5510, 5515, 5522, 5525, 5528, 5531, 5538, 5543, 5545, 5551, 5555, 5557, 5561, 5571, 5575, 5581, 5585, 5591, 5595, 5601, 5605, 5529]
```

2026-11-01 5,409 → 2026-12-04 5,529（+120）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `d1e2e6594f67` · [字段定义](../../DATASET.md)*
