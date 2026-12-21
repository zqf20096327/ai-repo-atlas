# aipoch/open-science

⭐ 4,050 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/aipoch/open-science) · [官网](https://aipoch.com/open-science) · 组织维护

**本地优先的桌面 AI 科研工作台：可复现研究与 agent 工作流**

面向科研人员的开源 AI 研究工作台，以桌面应用形式运行于 macOS/Windows/Linux，也提供独立 CLI 与本地 Web UI。用户在项目中描述研究目标、附文件并选择模型，agent 执行任务并生成带验证记录的 Notebook、可追溯 provenance 的结果；成果可打包为 .science 研究包供他人导入核验，或生成 Research Film 演示。通过 MCP 服务器（core/research/literature 三组）接入外部 agent 客户端，支持 Python/R 执行、PDF 提取与 OCR、语音旁白。模型后端由用户自行连接，需完成首次配置向导。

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

- .science 研究包：导出会话分支、文件版本与验证证据供他人追溯
- MCP 服务器接入外部 agent 客户端（core/research/literature 三组）
- Research Film 导出：HTML 播放器或 MP4，本地旁白或语音服务
- 桌面版 + 独立 CLI/Web UI 双形态，内含 Node.js 免单独安装

## 适用场景

- 管理科研项目会话并生成可追溯的 Notebook 与图表
- 将研究结果打包为 .science 包供同行导入核验证据
- 通过 MCP 让自己的 agent 客户端操作本地研究服务
- 把完成的会话制作成带旁白的演示影片

## 场景标签

`科研工具` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  AIPOCH Open-Science is a local-first open-source AI research workbench for reproducible science, with flexible mode
> L60: **Hand off a result with a `.science` package.** Export the conversation branches, file versions, Notebook records,

## 星数曲线

```mermaid
xychart-beta
    title "aipoch/open-science 星数(近 25 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 3886 --> 5761
    line [5557, 5561, 5571, 5575, 5581, 5585, 5591, 5595, 5601, 5605, 5529, 5533, 5035, 5036, 5042, 4961, 4962, 4964, 4970, 4582, 4586, 4080, 4083, 4042, 4050]
```

2026-11-22 5,557 → 2026-12-21 4,050（-1,507）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e36ce0f169c6` · [字段定义](../../DATASET.md)*
