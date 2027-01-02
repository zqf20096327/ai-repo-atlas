# open-winmale/wmshare

⭐ 54 · Python · BSD-3-Clause · 推送 2026-12-31 · [GitHub](https://github.com/open-winmale/wmshare) · [官网](https://open.winmale.com) · 组织维护 · 中文 README

**面向个人投资者的 A股/港股/美股财经数据 Python SDK**

赢麻开放平台的官方 Python SDK，提供 41 个数据域、494 个底层函数、3109 个指标代码的 A股/港股/美股数据查询，覆盖 K线、分时、资金流、财报、估值分位、可转债、ETF、宏观等。指标由服务端预计算直出，口径与单位统一。无需注册即可通过 from_env 匿名取数，付费分免费/基础/专业三档。另提供 MCP server（本地 stdio 与远程托管）、llms.txt 索引与 46 个金融 Skill，供 AI 客户端接入；EC 按取数行计费，带成本估算接口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 41 数据域 / 494 函数 / 3109 指标码，A+港+美三市场数据
- 估值分位、多窗口均值等行业相对位由服务端预计算直出
- 免注册匿名取数，免费档即可日常使用
- MCP server（stdio + 远程托管）与 Agent Skill 随包分发

## 适用场景

- Python 里查 A股/港股/美股的财报与估值数据
- 用 AI 助手自然语言查询股票指标与筛选
- 可转债/股息等投研场景的日更数据管道
- 低成本做个人投研与回测数据获取

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: ## 定位：个人金融数据库的 Python SDK
> L16: - **AI 亲和**：机器可读目录 + llms.txt + MCP server + Agent 技能；国内客户端优先 WorkBuddy、CodeBuddy、TRAE、通义 / Qoder，豆包工作、千问办公走 MCP
> L213: - **MCP server**：29 个 task tools + **全部 310 个 friendly API**（286 核心 + 24 个组合接口，`wmshare_call(target=..., mode="api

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e52af477f019` · [字段定义](../../DATASET.md)*
