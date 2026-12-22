# Coff0xc/catchclaw

⭐ 35 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Coff0xc/catchclaw) · [官网](https://github.com/Coff0xc/catchclaw) · 个人维护

**自托管 AI/LLM 平台的授权安全评估工具箱（Go 单二进制）**

面向自托管 AI 基础设施（聊天 UI、agent 平台、推理服务器、向量数据库、MLOps 控制台）的单二进制安全评估工具：先通过端口扫描与关键词指纹识别服务（26 个平台 profile），再探测默认凭据、未授权 API、SSRF、RCE 等已知路径，支持 43 条多阶段攻击链在步骤间传递窃取的 token，并以 confirmed/signal 置信分级输出 JSON/HTML/Markdown/SARIF 报告与 Mermaid 攻击图。内置 MCP server 可接入 AI 助手、Go SDK 可嵌入。强调仅限书面授权目标使用。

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

- 408 个模块：101 手写 exploit、264 HTTP 检查、43 状态传递攻击链
- 26 个 AI 平台 profile，覆盖 Open-WebUI、Dify、Ollama、vLLM、Milvus 等
- ATT&CK 风格 DAG 编排与置信分级风险评分（confirmed/signal）
- 内置 Nuclei 模板执行、本地 OOB 验证器与 skillscan 供应链扫描

## 适用场景

- 对自有部署的自托管 AI 平台做授权渗透评估
- 在 CI 中用 --fail-on 门禁拦截新出现的安全发现
- 通过 OSINT dork 与指纹识别排查暴露的 AI 服务
- 扫描本地 skill/插件包的供应链风险

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3:  Authorized security assessment for self-hosted AI / LLM platforms
> L32: CatchClaw is a **single-binary assessment toolkit** for self-hosted AI infrastructure: chat UIs, agent platforms, i
> L77: - **26 platform profiles** — endpoints, capabilities, fingerprint markers

## 星数曲线

```mermaid
xychart-beta
    title "Coff0xc/catchclaw 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-21", "2026-12-22"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 35]
```

2026-11-27 33 → 2026-12-22 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `7c6bcc8dd4bd` · [字段定义](../../DATASET.md)*
