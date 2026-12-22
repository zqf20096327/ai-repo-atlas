# open-winmale/wmshare

⭐ 48 · Python · BSD-3-Clause · 推送 2026-12-21 · [GitHub](https://github.com/open-winmale/wmshare) · [官网](https://open.winmale.com) · 组织维护 · 中文 README

**个人投资者的 A股/港股/美股财经数据 Python SDK**

开放平台 winmale.com 的官方 Python 封装：通过 40 个数据域、486 个底层函数、3056 个指标代码读取 K 线、分时、资金流、财报、估值分位等结构化数据，指标由服务端预计算直出。取数按 EC 计费，`Client.from_env()` 免注册可用匿名额度；同时提供 CLI 命令直接输出 md/csv/xlsx。AI 接入方式包括本地 stdio 与官方远程托管的 MCP server、随包分发的 Agent skill 与 llms.txt 索引。旧版客户端批量取数会被服务端拦截，README 要求先确认版本。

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

- 40 个数据域 · 486 个函数 · 3056 个指标代码，覆盖 A股/港股/美股
- MCP server 双通道：本地 stdio 与官方远程托管端点
- 免注册 `Client.from_env()` 即可取真实数据，免费版可用
- CLI 装完即得，四个任务动词直出 md/csv/xlsx

## 适用场景

- 用 Python 拉取 A股/港股/美股行情与财报做投研
- 在 MCP 兼容的 AI 客户端里用自然语言查财经数据
- 用 10 行代码做全市场高股息+低估值选股
- 生成可转债/股息全景等日更图文报告

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: ## 定位：个人投资者的首选数据接入方案
> L16: - **AI 亲和**：机器可读目录 + llms.txt + MCP server + Agent 技能；国内客户端优先 WorkBuddy、CodeBuddy、TRAE、通义 / Qoder，豆包工作、千问办公走 MCP
> L213: - **MCP server**：29 个 task tools + **全部 289 个 friendly API**（265 核心 + 24 个组合接口，`wmshare_call(target=..., mode="api

## 星数曲线

```mermaid
xychart-beta
    title "open-winmale/wmshare 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-18", "2026-12-19", "2026-12-22"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48, 48]
```

2026-12-12 46 → 2026-12-22 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4ecb89a7bdcd` · [字段定义](../../DATASET.md)*
