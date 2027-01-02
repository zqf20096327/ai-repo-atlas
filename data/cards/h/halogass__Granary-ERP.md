# halogass/Granary-ERP

⭐ 9 · Rust · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/halogass/Granary-ERP) · [官网](https://github.com/halogass/Granary-ERP/wiki) · 个人维护

**面向中小企业的自托管开源 ERP，内置 AI 助手**

Granary 是自托管的免费 ERP，覆盖 CRM 与销售、财务与多币种、HR 与薪酬、项目、制造与库存、采购、营销、知识库等模块。AI 助手 Nary 内嵌于业务流程：线索评分、起草回复/报价/发票、读取附件与转录语音、按 SOP 回答问题；所有对外提交的动作以卡片形式交由人工批准，工具以登录者权限运行。技术栈为 Rust 后端 + Next.js 前端，通过 Docker Compose 单服务器部署，AI 模型自带（bring your own model）并支持 MCP 接入自有 AI 客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 起草的对外动作以卡片人工批准，可配置哪些动作后续自动执行
- 支持 Anthropic/OpenAI/Gemini/DeepSeek/Ollama 等按任务选择模型，带月度预算上限
- 同一套工具经 MCP 暴露给自有 AI 客户端，按个人权限收窄
- 覆盖 CRM/财务/HR/制造库存/采购/营销等模块，业务参数在 UI 中配置

## 适用场景

- 中小企业一站式管理销售、财务、库存与人事
- 让 AI 起草报价、回复与发票后人工一键应用
- 通过 MCP 把 ERP 工具接入自己的 AI 客户端

## 场景标签

 · 领域:企业应用/ERP

## 证据(README 行号)

> L28: Granary is a free, self-hosted ERP for small and mid-sized companies, with an AI assistant, **Nary**, built into it
> L34: One web application covers CRM and sales, finance, HR and payroll, projects, manufacturing and inventory,
> L37: OpenAI-compatible API, Gemini, DeepSeek, or a local model through Ollama), or connect your own AI client over MCP.

## 星数曲线

```mermaid
xychart-beta
    title "halogass/Granary-ERP 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 10
    line [3, 5, 6, 7, 8, 9, 9]
```

2026-12-07 3 → 2027-01-02 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `a27bd3644dc3` · [字段定义](../../DATASET.md)*
