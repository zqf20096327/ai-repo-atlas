# open-winmale/wmshare

⭐ 52 · Python · BSD-3-Clause · 推送 2026-12-24 · [GitHub](https://github.com/open-winmale/wmshare) · [官网](https://open.winmale.com) · 组织维护 · 中文 README

**面向个人投资者的 A股/港股/美股财经数据 Python SDK**

开放平台的官方 Python 封装，提供 K 线/分时/资金流/财报/估值分位等 41 个数据域、491 个底层函数的取数接口，统一口径与单位校验，估值分位等指标由服务端预计算直出。内置机器可读接口目录与 CLI（装完即得 wmshare 命令）。提供 MCP server（本地 stdio 与官方远程托管两种接入）与随包分发的 Agent skill，面向国内 AI 客户端列有接入矩阵。匿名免注册可用，档位免费/基础版/专业版按额度计费，非逐笔 Level-2 数据。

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

- 41 数据域 · 491 函数 · 3056 指标码的内置可检索目录
- MCP server 两种接入：本地 stdio 与官方远程托管
- 估值分位、多窗口均值等指标服务端预计算直出
- 免注册 from_env() 即可取真实数据，附 CLI 出 md/csv/xlsx

## 适用场景

- 筛选高股息且估值处于低位的股票
- 在 AI 客户端里用自然语言查询财报与资金流数据
- 生成可转债全景日报等图文投研产出物

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L9: **个人投资者的首选数据接入方案**——不用自建数据管线、不必另购机构终端，一个 SDK 拿全 A股/港股/美股：
> L16: - **AI 亲和**：机器可读目录 + llms.txt + MCP server + Agent 技能；国内客户端优先 WorkBuddy、CodeBuddy、TRAE、通义 / Qoder，豆包工作、千问办公走 MCP
> L213: - **MCP server**：29 个 task tools + **全部 294 个 friendly API**（270 核心 + 24 个组合接口，`wmshare_call(target=..., mode="api

## 星数曲线

```mermaid
xychart-beta
    title "open-winmale/wmshare 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25"]
    y-axis "stars" 45 --> 53
    line [46, 47, 48, 50, 52]
```

2026-12-12 46 → 2026-12-25 52（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `597c60d6aeaa` · [字段定义](../../DATASET.md)*
