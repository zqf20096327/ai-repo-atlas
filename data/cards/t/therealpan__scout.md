# therealpan/scout

⭐ 7 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/therealpan/scout) · [官网](https://scout.pallanca.net) · 个人维护 · 中文 README

**对话式 B2B 线索发现工具：从官方工商登记查找并排名企业**

通过对话从官方工商登记与开放数据中查找、筛选、排序并导出 B2B 线索的工具。将自然语言请求转为结构化筛选条件（国家、地区、角色、产品、NACE/NAF 活动代码），可在 OpenRouter 模型 key 缺失时以规则方式运行；对候选企业逐个核对相关性，必要时读取企业官网；覆盖 11 国集成数据源与多项回退/富化源，支持 CSV/XLSX/PDF/JSON 导出。支持英意双语，本地以 Python 3.12 + uv 运行，另有 Vercel 部署入口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言请求转为结构化筛选条件，无模型 key 时以规则方式降级运行
- 逐企业相关性核对，可疑时读取企业官网
- 11 国官方工商登记集成，含海关与开放数据源
- 导出 CSV、XLSX、PDF 或 JSON

## 适用场景

- 按产品与地区查找进口商/制造商名单
- 核实企业注册号、VAT 号与活动代码
- 无注册集成国家寻找并接入官方开放数据源

## 场景标签

`聊天机器人` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: Scout builds lists of companies from a conversation. You write what you need ("coffee importers in Norway", "pharmac
> L19: 1. **Understands the request.** A small language model (through OpenRouter) turns the sentence into structured crit

## 星数曲线

```mermaid
xychart-beta
    title "therealpan/scout 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-28", "2026-12-30"]
    y-axis "stars" 4 --> 8
    line [5, 6, 7, 7]
```

2026-12-18 5 → 2026-12-30 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e0e8a975e0c6` · [字段定义](../../DATASET.md)*
