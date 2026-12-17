# open-winmale/wmshare

⭐ 46 · Python · BSD-3-Clause · 推送 2026-12-16 · [GitHub](https://github.com/open-winmale/wmshare) · [官网](https://open.winmale.com) · 组织维护 · 中文 README

**面向个人投资者的 A股/港股/美股 Python 数据 SDK**

wmshare 是开放平台 winmale.com 的官方 Python SDK，提供 36 个数据域、465 个底层函数、3029 个指标代码，覆盖 K线、财报、股东、龙虎榜、转债、ETF、宏观与港美股数据。指标由服务端预计算直出，统一口径与单位；免注册可通过 from_env() 取匿名数据，长期使用需配 AppID 凭证并按 EC 计费。附 CLI 命令、本地 MCP server、agent skill 与 llms.txt 索引，供 AI 助手直接引用接口目录。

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

- 36 个数据域 · 465 个底层函数 · 3029 个指标代码，覆盖 cn/hk/us 三市场
- 估值分位、多窗口均值等行业相对指标服务端预计算直出
- 本地 stdio MCP server（29 个 task tools）与随包分发的 agent skill
- CLI 装完即得，四个任务动词直出 md/csv/xlsx

## 适用场景

- 用几十行 Python 筛选高股息且估值处于低位的股票
- 生成可转债全市场日更报告与条款事件日历
- 在 Cursor / Claude 等助手里通过 MCP 自然语言查询行情与财报数据
- 以最小样本按需取数做个股研究与回测数据补充

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L9: **个人投资者的最优选择**——不用自建数据管线、不必另购企业级数据服务，一个 SDK 拿全 A股/港股/美股：
> L16: - **AI 亲和**：机器可读目录 + llms.txt + MCP server + Agent 技能，AI 可直接引用
> L221: - **先查目录再写代码**：`python3 -c "import wmshare; print(wmshare.load().search('股息'))"`

## 星数曲线

```mermaid
xychart-beta
    title "open-winmale/wmshare 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-17"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-12-12 46 → 2026-12-17 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `b30818438090` · [字段定义](../../DATASET.md)*
