# adsorgcn/AdsPilot

⭐ 29 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/adsorgcn/AdsPilot) · [官网](https://ilang.ai) · 个人维护 · 中文 README

**交给自有 Agent 无人值守跑搜索广告与联盟投流的工具基座**

把搜索广告（SEM/Google Ads）与联盟（CJ、Impact）投放能力做成主干加插件：主干提供 40 个 JSON/MCP 工具、无人值守日循环、归因对账、SOUL 判断层与写门控，插件对接 Google Ads、CJ、Impact、Cloudflare 落地位等外部 API。以 Python 标准库脚本与 npm `adspilot` 包分发，无后台无账号系统，凭据留在用户本机。设计给 DeepSeek Harness、Claude Code、Codex 等 MCP 客户端驱动；合规姿态（不造流量、不模拟点击、单账号）写死不可放行；判断层只给建议，外部写入需 --apply 与配置双开关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 40 个标准 JSON/MCP 工具与 DSH 插件组合包 `adspilot`，仅用 Python 标准库
- 无人值守日循环：自检→拉报表→对账→转化灌回→report.json/report.log
- iLang v5 的 11 维向量与冻结 f_v5 判断层，输出建议而非闸门
- 双开关写门控（--apply + 配置布尔 true）与 --dry-run 默认调度模板

## 适用场景

- 让自有 Agent 每天自动跑 Google Ads 与 CJ/Impact 投放、对账、灌转化
- 在自己的账号与机器上投放，不托管凭据给第三方 SaaS
- 为新增广告/联盟平台按契约加插件目录而不改主干

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: AdsPilot 反过来，是「你的 Agent 替你干活」。仓库里没有一个要编译的程序、没有后台、没有账号系统。它是一套写给 Agent 看的使用方法，加一组只用 Python 标准库的小脚本（同时提供 40 个标准 JSON /
> L29: plugins/      插件：traffic/google-ads（含 oauth_helper） · affiliate/{cj,impact} · judgment/{llm,jev,soul-api,_template}

## 星数曲线

```mermaid
xychart-beta
    title "adsorgcn/AdsPilot 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-17", "2027-01-02"]
    y-axis "stars" 27 --> 31
    line [28, 30, 29, 29]
```

2026-12-03 28 → 2027-01-02 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `f76ceca079c6` · [字段定义](../../DATASET.md)*
