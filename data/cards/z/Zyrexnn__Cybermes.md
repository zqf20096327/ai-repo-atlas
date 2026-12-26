# Zyrexnn/Cybermes

⭐ 1,124 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Zyrexnn/Cybermes) · 个人维护

**面向 AI agent 的授权渗透测试与漏洞赏金自动化框架**

Cybermes 是一个进攻性安全自动化框架，面向授权的漏洞赏金、侦察、漏洞研究与结构化报告场景。核心机制是原生 Go 实现的 MCP 服务器（cybermes-mcp），向 AI 编码环境暴露 34 个安全工具与 200+ 离线 SOP 知识库，由宿主 AI 模型充当推理引擎；框架侧提供 fail-closed 的 scope.yaml 授权检查、DNS 固定与 SSRF 禁止名单、HMAC 签名的证据链，以及 PoE 0–4 验证门（>= medium 的发现须经证据验证与差分比对才能记录）。另提供可选的 Hermes CLI 无头模式与 Docker 部署。README 强调仅限授权使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 Go MCP 服务器暴露 34 个带护栏的安全工具
- PoE 0–4 证据验证门与 HMAC-SHA256 证据溯源清单
- 200+ 离线 SOP 知识库（含 PayloadsAllTheThings、HackTricks 数据集）
- 预配置 subfinder/httpx/katana/ffuf/nuclei/sqlmap 侦察管线

## 适用场景

- 授权漏洞赏金项目中的自动化侦察与端点模糊测试
- 在 Cursor/Claude Desktop 等 AI 客户端中调用安全工具做评估
- 无头 CI 环境下运行安全评估并生成 Markdown/HTML/PDF 报告
- 本地搭建模拟漏洞应用做安全工具测试

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L39: > **Recommended for AI Agents:** Use **Cybermes MCP Server (`cybermes-mcp`)** instead of the standalone CLI harness
> L144: In the MCP workflow, **Cybermes operates as a native JSON-RPC 2.0 server (`cybermes-mcp`)** providing 34 specializ

## 星数曲线

```mermaid
xychart-beta
    title "Zyrexnn/Cybermes 星数(近 24 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1068 --> 1129
    line [1073, 1076, 1077, 1079, 1080, 1085, 1090, 1093, 1094, 1098, 1101, 1103, 1107, 1109, 1110, 1111, 1112, 1114, 1118, 1120, 1122, 1123, 1124, 1124]
```

2026-11-27 1,073 → 2026-12-26 1,124（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7434d8a2e9f6` · [字段定义](../../DATASET.md)*
