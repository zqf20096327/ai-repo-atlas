# cyanheads/clinicaltrialsgov-mcp-server

⭐ 102 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/cyanheads/clinicaltrialsgov-mcp-server) · [官网](https://www.npmjs.com/package/clinicaltrialsgov-mcp-server) · 个人维护

**面向 MCP 客户端的 ClinicalTrials.gov 检索与患者匹配服务器**

以 MCP 服务器形式接入 ClinicalTrials.gov（美国国家医学图书馆试验注册库，600K+ 研究）：提供 7 个工具覆盖全文/字段检索、按 NCT ID 获取完整方案记录与已发布结果、字段名与有效值发现、快速计数，以及按年龄/性别/地点/病况匹配招募中试验的资格初筛工具（不校验纳入/排除标准，结果中会以 notice 说明）。支持 STDIO 与 Streamable HTTP 两种传输，提供 1 个资源、1 个提示模板与 1 个技能文件，无需 API key，另有公开托管端点与 Docker 镜像。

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

- 7 个 MCP 工具：检索、取记录、取结果、计数、字段发现、资格初筛
- 患者画像按地点名称或经纬度距离匹配招募中试验，输出各阶段漏斗计数
- STDIO 与 Streamable HTTP 传输，提供 npm 包、Docker 镜像与公开托管端点
- 附带 skill 文件说明查询语法与状态词汇表

## 适用场景

- 让 Claude Desktop/Cursor/VS Code 等 MCP 客户端检索与解读临床试验数据
- 为患者按年龄、性别、地点初筛候选招募试验
- 分析某治疗领域的试验格局（计数与检索工具）
- 获取已完成研究的结果章节（结局指标、不良事件、受试者流程）

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L2:  Search ClinicalTrials.gov trials, retrieve study details and results, and match patients to candidate trials via MC
> L15: Search 600K+ studies on ClinicalTrials.gov, the US National Library of Medicine's trial registry. Fetch full study 
> L47: Plugin installs load it from `skills/`; MCP clients that support the Skills extension read it as `skill://clinicalt

## 星数曲线

```mermaid
xychart-beta
    title "cyanheads/clinicaltrialsgov-mcp-server 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-22", "2026-11-28", "2026-12-04", "2026-12-05"]
    y-axis "stars" 97 --> 104
    line [99, 98, 100, 101, 102, 103, 102, 102]
```

2026-11-02 99 → 2026-12-05 102（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `23a583fd04d5` · [字段定义](../../DATASET.md)*
