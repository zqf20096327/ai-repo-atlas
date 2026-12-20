# cyanheads/clinicaltrialsgov-mcp-server

⭐ 104 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/cyanheads/clinicaltrialsgov-mcp-server) · [官网](https://www.npmjs.com/package/clinicaltrialsgov-mcp-server) · 个人维护

**面向 MCP 客户端的 ClinicalTrials.gov 试验检索与患者匹配服务器**

以 MCP 协议封装 ClinicalTrials.gov 注册库的服务器：提供 7 个工具（研究检索、按 NCT ID 取完整记录、计数、字段值/定义发现、已发布结果获取、患者资格匹配）、1 个资源、1 个提示模板与 1 个技能文件。支持 STDIO 与 Streamable HTTP 两种传输，提供公共托管端点，无需 API key。分页、字段选择与结果分段均有大小上限与截断披露机制，错误以类型化错误码返回。通过 npm 包、Docker 镜像或源码分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个 MCP 工具覆盖检索、记录获取、计数、字段发现、结果与患者匹配
- 患者按年龄/性别/条件/地理位置（含距离半径）匹配招募中的试验
- 支持 STDIO 与 Streamable HTTP 传输，并提供公共托管端点
- 分页、结果分段与字段裁剪带截断披露与类型化错误码

## 适用场景

- 让 Claude Desktop、Codex、Copilot 等 MCP 客户端检索临床试验数据
- 按患者画像查找正在招募的候选试验及站点联系方式
- 分析某治疗领域的试验格局与已发布结果

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L2:  Search ClinicalTrials.gov trials, retrieve study details and results, and match patients to candidate trials via MC
> L15: Search 600K+ studies on ClinicalTrials.gov, the US National Library of Medicine's trial registry. Fetch full study 
> L11: **Public Hosted Server:** https://clinicaltrials.caseyjhand.com/mcp

## 星数曲线

```mermaid
xychart-beta
    title "cyanheads/clinicaltrialsgov-mcp-server 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-28", "2026-12-04", "2026-12-10", "2026-12-18", "2026-12-20"]
    y-axis "stars" 100 --> 105
    line [101, 102, 103, 102, 103, 104, 104]
```

2026-11-21 101 → 2026-12-20 104（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9b4d1b1653ea` · [字段定义](../../DATASET.md)*
