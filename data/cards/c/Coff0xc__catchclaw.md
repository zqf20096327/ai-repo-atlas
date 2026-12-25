# Coff0xc/catchclaw

⭐ 35 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Coff0xc/catchclaw) · [官网](https://github.com/Coff0xc/catchclaw) · 个人维护 · 中文 README

**对企业 AI/LLM 平台做授权安全评估的 Go 工具包**

CatchClaw 是一个单二进制的 AI 基础设施安全评估工具，覆盖聊天 UI、agent 平台、推理服务器、向量数据库和 MLOps 控制台。评估引擎包含 408 个模块、43 条多阶段攻击链，按授权目标执行端口发现、路径探测、默认凭据检查与 CVE 形态 HTTP 检查，结果按 confirmed/signal 置信分层评分，输出 JSON/HTML/Markdown/SARIF 报告。另提供 AI-BOM + 证据包 + 签名验收档案的发布验收工作流，以及 MCP server、OSINT 接口和本地 Web 工作台。每个目标均要求书面授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 408 个注册模块、43 条多阶段攻击链的 DAG 编排评估引擎
- 26 个自托管 AI 平台指纹档案（聊天 UI/推理服务器/向量库/MLOps）
- confirmed/signal 置信分层评分与 baseline diff、CI 门禁
- AI-BOM + 签名验收档案的发布验收工作流，缺失证据不通过

## 适用场景

- 评估公司内部部署的自托管 AI 平台是否存在暴露面或默认凭据
- 供应商通告发布后核对哪些部署受影响并验证升级结果
- 发布前用证据包和签名验收档案做 AI 安全验收
- 离线扫描本地 skill/plugin 包的供应链风险

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L63: CatchClaw is a **single-binary assessment toolkit** for self-hosted AI infrastructure: chat UIs, agent platforms, i
> L109: - **Chat / agents** — Open-WebUI, Dify, FastGPT, LobeChat, LibreChat, NextChat, AnythingLLM, Flowise, RagFlow, Lan

## 星数曲线

```mermaid
xychart-beta
    title "Coff0xc/catchclaw 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-21", "2026-12-25"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 35]
```

2026-11-27 33 → 2026-12-25 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6a1129f400cc` · [字段定义](../../DATASET.md)*
