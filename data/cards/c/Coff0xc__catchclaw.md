# Coff0xc/catchclaw

⭐ 35 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Coff0xc/catchclaw) · [官网](https://github.com/Coff0xc/catchclaw) · 个人维护 · 中文 README

**对自托管 AI 平台做授权安全评估的 Go 单二进制工具**

面向企业自托管 AI 基础设施的授权评估工具包，将审批记录、运行时证据、网关配置与厂商通告纳入同一审查流程。覆盖 26 个平台画像（聊天/Agent 平台、推理服务、向量库、MLOps 控制台），提供 408 个模块：端口扫描与指纹识别、默认凭据探测、多阶段攻击链、本地 OOB 验证、技能包供应链扫描。输出 JSON/HTML/Markdown/SARIF 报告，证据按 confirmed/signal 分级计分；release 评审走 AI-BOM + 策略 → 证据包 → 签名验收档案 → 漂移门禁的流程。要求对每个目标具备书面授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 408 个注册模块（101 手写 exploit、264 HTTP 检查、43 条攻击链）与 ATT&CK 式 DAG 编排
- 26 个平台画像：Dify、LobeChat、Ollama、vLLM、ChromaDB 等
- AI-BOM + 签名验收档案 + 漂移门禁的发布评审流程，缺失证据永不判通过
- skillscan 离线技能包供应链扫描与本地 OOB 回调验证

## 适用场景

- 授权前提下扫描公司部署的 AI Agent 平台的安全风险
- 在厂商发布安全通告后定位受影响的内部部署并跟踪修复
- 发布前将系统清单、测试报告与本地检查汇成可离线复核的验收档案
- 离线审查本地技能/插件包的供应链风险

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L63: CatchClaw is a **single-binary assessment toolkit** for self-hosted AI infrastructure: chat UIs, agent platforms, i
> L35: The release workflow is AI-BOM + Assurance Overlay + policy → evidence bundle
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `179061ee189f` · [字段定义](../../DATASET.md)*
