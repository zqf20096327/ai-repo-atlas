# Coff0xc/catchclaw

⭐ 35 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Coff0xc/catchclaw) · [官网](https://github.com/Coff0xc/catchclaw) · 个人维护

**授权前提下的 AI/LLM 平台安全评估与验收工具集**

Go 编写的单二进制安全评估工具，面向自托管 AI 基础设施（聊天 UI、agent 平台、推理服务器、向量库、MLOps 控制台）。提供 408 个评估模块：端口扫描与 26 个平台指纹识别、默认凭据/未授权 API/CVE 形态 HTTP 探测、43 条多阶段攻击链、本地 OOB 验证器、技能包供应链离线扫描；输出 JSON/HTML/Markdown/SARIF 报告并支持 CI 门禁。v7.x 引入 AI-BOM + 策略 + 签名验收档案的发布决策流程。README 明确要求对每个目标取得事先书面授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 408 个模块（101 手写 exploit、264 HTTP 检查、43 攻击链），DAG 编排执行
- 26 个 AI 平台指纹档案，覆盖聊天/agent、推理、MLOps、向量库四类
- 置信分级（confirmed/signal）风险评分与基线 diff、--fail-on CI 门禁
- accept 子命令：AI-BOM + 策略 → 证据包 → 签名验收档案 → 漂移与挑战门禁

## 适用场景

- 对自己运营的 Dify/LobeChat/Ollama 等实例做上线前安全验收
- 在 CI 中以 --fail-on 门禁阻断含已确认漏洞的发布
- 离线扫描本地 skill/plugin 包的供应链风险
- 通过 MCP 服务器把扫描能力接入 AI 助手

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L36: CatchClaw is an open-source AI Security Acceptance system. It brings inventory,
> L69: CatchClaw is a **single-binary assessment toolkit** for self-hosted AI infrastructure: chat UIs, agent platforms, i
> L115: - **Chat / agents** — Open-WebUI, Dify, FastGPT, LobeChat, LibreChat, NextChat, AnythingLLM, Flowise, RagFlow, Lan

## 星数曲线

```mermaid
xychart-beta
    title "Coff0xc/catchclaw 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-21", "2026-12-23"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 35]
```

2026-11-27 33 → 2026-12-23 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e3037b8a63b6` · [字段定义](../../DATASET.md)*
