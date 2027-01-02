# open-winmale/wmshare

⭐ 54 · Python · BSD-3-Clause · 推送 2027-01-01 · [GitHub](https://github.com/open-winmale/wmshare) · [官网](https://open.winmale.com) · 组织维护 · 中文 README

**个人投资者的 A股/港股/美股财经数据 Python SDK**

赢麻了个人金融数据库的官方 Python SDK：统一接口取 A股/港股/美股的 K线、分时、资金流、财报、估值分位等数据，内置 41 数据域 / 494 函数 / 3109 指标码目录，指标由服务端预计算直出。免注册即可匿名取数，按 EC 计费，分免费/基础/专业三档。面向 AI 提供机器可读目录、llms.txt、MCP server（本地 stdio 与远程托管）及随包分发的 Agent Skill。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 41 个数据域、494 个底层函数、3109 个指标代码的统一财经数据接口
- 估值分位、多窗口均值、行业相对位由服务端预计算直出
- 提供 MCP server（本地 stdio + 官方远程托管）与随包分发的 Agent Skill
- 免注册匿名取数，CLI 支持筛选/排行/成稿直出 md/csv/xlsx

## 适用场景

- 用 Python 查询 A股/港股/美股的行情、财报与估值数据
- 在 AI 助手或 Agent 中通过 MCP/Skill 用自然语言查金融数据
- 筛选高股息、低估值等条件的全市场选股
- 生成可转债或股息相关的日更图文报告

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L9: ## 定位：个人金融数据库的 Python SDK
> L11: **个人金融数据库的官方 Python SDK**——赢麻了是面向个人投资者的个人金融数据库；wmshare 不用自建数据管线、不必另购机构终端，一个 SDK 拿全 A 股 / 港股 / 美股：
> L218: - **MCP server**：29 个 task tools + **全部 310 个 friendly API**（286 核心 + 24 个组合接口，`wmshare_call(target=..., mode="api

## 星数曲线

```mermaid
xychart-beta
    title "open-winmale/wmshare 星数(近 8 点)"
    x-axis ["2026-12-12", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 45 --> 55
    line [46, 47, 48, 50, 52, 53, 54, 54]
```

2026-12-12 46 → 2027-01-02 54（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f0925baf107f` · [字段定义](../../DATASET.md)*
