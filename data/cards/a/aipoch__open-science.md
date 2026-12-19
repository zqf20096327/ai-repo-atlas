# aipoch/open-science

⭐ 4,083 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/aipoch/open-science) · [官网](https://aipoch.com/open-science) · 组织维护

**科研人员的本地优先 AI 研究工作台，产出可复现的研究记录**

面向科研工作流的桌面应用，覆盖文献管理、Notebook、Python/R 执行与 agent 会话，每个结果通过 Provenance 追溯输入证据。核心机制是可分享的 .science 研究包（含会话分支、文件版本、验证记录）与 Research Film 演示导出。模型后端由用户自行配置，支持通过 MCP 接入外部 agent 客户端，提供桌面安装包与独立 CLI/Web UI 两种形态。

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

- .science 研究包：导出会话、文件版本与验证记录供他人溯源
- Research Film 从录制会话生成演示，支持多语言旁白导出
- MCP 服务器（Core/Research/Literature）供外部 agent 连接操作
- 团队文献库同步与本地 PDF 提取、OCR、语音模型

## 适用场景

- 把研究结论连同证据打包分享给团队审阅
- 让外部 agent 通过 MCP 在本地数据上执行科研任务
- 管理项目文献、引用样式并生成 AI 综述
- 生成研究过程演示视频用于汇报

## 场景标签

`科研工具` `OCR` · 领域:学习与行业

## 证据(README 行号)

> L3:  AIPOCH Open-Science is a local-first open-source AI research workbench for reproducible science, with flexible mode
> L127: 2. Attach files, select a model and approval mode, then send the task. Use `@` to reference project files or `/` t

## 星数曲线

```mermaid
xychart-beta
    title "aipoch/open-science 星数(近 25 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 3928 --> 5757
    line [5551, 5555, 5557, 5561, 5571, 5575, 5581, 5585, 5591, 5595, 5601, 5605, 5529, 5533, 5035, 5036, 5042, 4961, 4962, 4964, 4970, 4582, 4586, 4080, 4083]
```

2026-11-20 5,551 → 2026-12-19 4,083（-1,468）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `49f40e482c05` · [字段定义](../../DATASET.md)*
