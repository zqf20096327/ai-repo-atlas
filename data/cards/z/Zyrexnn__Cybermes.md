# Zyrexnn/Cybermes

⭐ 1,133 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Zyrexnn/Cybermes) · 个人维护

**给安全研究者的自治渗透测试与漏洞赏金 agent 框架**

面向授权渗透测试、漏洞赏金与侦察场景的自动化框架：以原生 Go MCP 服务器（cybermes-mcp）接入 15 个 AI 客户端，提供 43 个带护栏的原生安全工具，覆盖探测、爬取、子域发现、模糊测试、IDOR/注入探针、Nuclei 模板扫描与 OpenAPI/GraphQL 摄取。每次请求经 scope.yaml 与 fail-closed 守卫层（DNS pinning、SSRF 黑名单、速率与预算限制）；中危以上发现须通过 PoE 0–4 证据门校验，输出 HTML/PDF 报告与签名 ZIP。另提供 Hermes CLI 独立流程用于终端与 CI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 43 个原生 MCP 安全工具与 fail-closed 守卫层（scope.yaml、DNS pinning、请求预算）
- PoE 0–4 证据门：中危以上发现须有 HMAC 签名的取证引用
- 200+ 安全 playbook 与离线漏洞知识检索
- 接入 15 个 AI 客户端（Claude Desktop、Cursor、VS Code 等），并支持 Telegram 远程执行

## 适用场景

- 授权漏洞赏金项目的自动化侦察与验证
- 红队评估中生成带证据链的结构化报告
- CI 流水线中无头运行安全评估
- 在本地沙箱靶机上安全测试框架

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L18:  Authorized bug bounty hunting, reconnaissance, vulnerability verification, and structured reporting — powered by a
> L87: - **Guard Layer (Fail-Closed):** Every request is checked against `scope.yaml`, routed through `httpguard` (DNS pin
> L26: Connects all native guarded MCP security tools (live count via `npx -y cybermes-mcp doctor`), resources, and prompt

## 星数曲线

```mermaid
xychart-beta
    title "Zyrexnn/Cybermes 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1081 --> 1137
    line [1085, 1090, 1093, 1094, 1098, 1101, 1103, 1107, 1109, 1110, 1111, 1112, 1114, 1118, 1120, 1122, 1123, 1124, 1125, 1127, 1131, 1133, 1133]
```

2026-12-03 1,085 → 2027-01-02 1,133（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b090b9af5546` · [字段定义](../../DATASET.md)*
