# Sumora/people-api

⭐ 11 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Sumora/people-api) · [官网](https://trysumora.com/people-api) · 个人维护

**给开发者查公司信息的 API/MCP/CLI：回答附出处链接**

围绕公司网站提供四类查询：负责人是谁、公司做什么、近期发生了什么（招聘/融资/发布等）、以及谁可能成为买方。提供托管 API（按次计费，无结果不收费）、MCP 服务器（可接入 Claude/ChatGPT/Cursor/VS Code/Codex）、npm/pip 安装的 CLI，以及自托管方式（自带 Gemini 与 Linkup key）。每个回答附来源页面链接，附基准测试结果与局限说明：不含个人联系方式，不访问需登录的站点，遵守 robots.txt。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四类查询接口：who/company/signals/buyers，每条回答附来源页面
- MCP 服务器接入 Claude、ChatGPT、Cursor、VS Code、Codex
- npm 与 pip 均可安装，支持自托管（自备 GEMINI_API_KEY 与 LINKUP_API_KEY）
- 附带公开基准测试与'Leave me out'退出机制

## 适用场景

- 销售前了解目标公司的近期动态与决策人
- 在 Claude 或 Cursor 里通过 MCP 查询公司信息
- 自托管部署给自己的代理使用

## 场景标签

 · 领域:企业数据/销售线索

## 证据(README 行号)

> L3: **Give it a company's website. It tells you who runs it, what it does, what happened there lately and who may buy fr
> L22: |**People:** who runs this company?|`GET /v1/who?website=acme.com`|name, job, how sure, the page that says so|
> L46: **For an agent**, paste this: `Read https://freeapi.trysumora.com/llms.txt and set it up for me`. **In Claude, Chat

## 星数曲线

```mermaid
xychart-beta
    title "Sumora/people-api 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-31 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1051bce1722c` · [字段定义](../../DATASET.md)*
