# kan1z0rofficial/ai-job-finder-skill

⭐ 3 · Python · MIT · 推送 2026-11-15 · [GitHub](https://github.com/kan1z0rofficial/ai-job-finder-skill) · 个人维护

**给求职者的 AI agent 技能文件：按条件检索职位并输出结构化结果**

单个 SKILL.md 格式的求职技能文件，无需依赖、API key 或包安装，可在 Claude Code、Claude Projects、ChatGPT、Codex、OpenClaw、Kimi 等可读取指令的 agent 中运行。用户以自然语言描述职位需求（职业、城市、经验、办公/远程/轮班等格式），agent 通过 hh.ru 官方 API 或网页搜索返回职位表格、薪资中位数与检索日期，支持 JSON/CSV 导出与薪资报告（中位数、分位数、按城市/经验拆分）。限制：需 agent 具备网页搜索能力；不代为投递简历；源站可能有验证码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 SKILL.md，无依赖、无 API key、无包安装
- 通过 hh.ru 官方 API 搜索，无 token 时回退到网页搜索，不绕过验证码
- 固定表格输出含来源、薪资中位数与检索日期，禁止编造职位
- JSON/CSV 导出与薪资市场报告脚本（含 CI 合同测试与 evals）

## 适用场景

- 按城市、经验、工作格式检索职位并获得带来源的表格
- 输出 JSON/CSV 接入求职数据处理管道
- 生成某职业在某时段的薪资市场报告
- 在 LinkedIn/Indeed 等国际平台检索英文版职位

## 场景标签

 · 领域:求职/招聘信息聚合

## 证据(README 行号)

> L10: Универсальный AI-скилл для поиска работы. Один файл `SKILL.md` — без зависимостей, API-ключей и установки пакетов. 
> L41: ## 📦 Установка

## 星数曲线

```mermaid
xychart-beta
    title "kan1z0rofficial/ai-job-finder-skill 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `da8d6f4431b0` · [字段定义](../../DATASET.md)*
