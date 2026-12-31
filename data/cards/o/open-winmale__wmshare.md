# open-winmale/wmshare

⭐ 54 · Python · BSD-3-Clause · 推送 2026-12-30 · [GitHub](https://github.com/open-winmale/wmshare) · [官网](https://open.winmale.com) · 组织维护 · 中文 README

**个人投资者的 A股/港股/美股财经数据 Python SDK，AI 可直接调用**

开放平台 winmale.com 的官方 Python 封装：覆盖 41 个数据域、493 个底层函数、3056 个指标代码，含 K 线、分时、资金流、财报、估值分位等预计算指标；统一口径与单位校验做在客户端，支持免注册匿名取数与按 EC 计费的成本预估。AI 侧提供 MCP server（本地 stdio 与官方远程托管）、随包分发的 Agent skill 与 llms.txt 索引；不面向逐笔 Level-2/高频场景，云端数据服务需开放平台账号。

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

- 3056 个指标代码，估值分位/多窗口均值等行业相对位指标服务端预计算直出
- MCP server 双接入：本地 stdio（pip install "wmshare[mcp]"）与官方远程托管 Streamable HTTP
- skill 随包分发，可复制进 .agents/.cursor/.claude 等 skills 目录；附 46 个金融 Skill + 4 个投研 Role 的 SkillHub
- CLI 装完即得，四个任务动词直出 md/csv/xlsx，cost_estimate 取数前估 EC 成本

## 适用场景

- 写 Python 脚本查 A股财报、资金流与估值分位做日常研究
- 在 AI 助手里用自然语言查行情与财报（MCP/Skill 接入）
- 10 行代码筛高股息低估值的股票
- 生成可转债全景日报等图文投研成品

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L9: **个人投资者的首选数据接入方案**——不用自建数据管线、不必另购机构终端，一个 SDK 拿全 A股/港股/美股：
> L16: - **AI 亲和**：机器可读目录 + llms.txt + MCP server + Agent 技能；国内客户端优先 WorkBuddy、CodeBuddy、TRAE、通义 / Qoder，豆包工作、千问办公走 MCP
> L213: - **MCP server**：29 个 task tools + **全部 309 个 friendly API**（285 核心 + 24 个组合接口，`wmshare_call(target=..., mode="api

## 星数曲线

```mermaid
xychart-beta
    title "open-winmale/wmshare 星数(近 8 点)"
    x-axis ["2026-12-12", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 45 --> 55
    line [46, 47, 48, 50, 52, 53, 54, 54]
```

2026-12-12 46 → 2026-12-31 54（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `06eead2c7af7` · [字段定义](../../DATASET.md)*
