# echo-kevin04/AgentEval-Lite

⭐ 4 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/echo-kevin04/AgentEval-Lite) · [官网](https://echo-kevin04.github.io/AgentEval-Lite/) · 个人维护 · 中文 README

**零依赖的 LLM/智能体自动化评测工作台，含发版门禁**

本地运行的单文件式评测工作台：导入 CSV/JSON/JSONL/Excel 粘贴或 AI 自动生成的测试集后，通过 OpenAI 兼容 API 批量跑测，由 LLM-as-a-Judge 按 1–5 分 Rubric 逐条打分，输出 5 维雷达图、5×5 热力矩阵、P50/P90/P95 时延分布，并按合规、幻觉、通过率、时延阈值给出 GO/CONDITIONAL/NO-GO 发版门禁。零 pip/Docker/数据库依赖，双击或 python server.py 即可启动，另含 60 条内置基准与离线演示模式。面向 RAG 问答、智能客服等应用的开发者、产品与测试人员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种测试集导入方式：Excel 粘贴、文件拖拽、业务文档 AI 自动出题
- LLM-as-a-Judge 1–5 分 Rubric 打分，支持单对象与 A/B 对比评测
- 自动发版质量门禁：合规红线、幻觉均分、通过率、P95 时延四项判定
- 内置 60 条覆盖 5 大企业场景 × 5 大评测维度的基准用例

## 适用场景

- 改完 System Prompt 或换模型后批量回归测试 RAG 问答效果
- 对比同一模型的两套 Prompt 或同一 Prompt 的两个模型
- 发版前按质量门禁决定 GO/NO-GO 并导出评审报告
- 无 API Key 时用离线基准给团队演示评测流程

## 场景标签

`模型评测` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **零依赖、开箱即用的通用 AI 智能体自动化评测工作台**
> L24: **AgentEval Lite 的设计哲学**：**零 `pip install`、零 Docker、零数据库**——双击即可在本地浏览器打开。你可以把自己的业务问题从 Excel 复制粘贴进去，填上任意 OpenAI 兼容 A
> L37:  - 一键填充 **DeepSeek / 硅基流动 SiliconFlow / Google Gemini / 通义千问 DashScope / Kimi / OpenAI** 或任意自定义 OpenAI 兼容接口；

## 星数曲线

```mermaid
xychart-beta
    title "echo-kevin04/AgentEval-Lite 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `1db15a39de20` · [字段定义](../../DATASET.md)*
