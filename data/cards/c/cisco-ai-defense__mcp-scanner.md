# cisco-ai-defense/mcp-scanner

⭐ 1,162 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/cisco-ai-defense/mcp-scanner) · [官网](https://blogs.cisco.com/ai/securing-the-ai-agent-supply-chain-with-ciscos-open-source-mcp-scanner) · 组织维护

**扫描 MCP 服务器与工具的安全风险检测工具**

面向 MCP（Model Context Protocol）生态的 Python 安全扫描工具，提供 CLI、REST API 服务和 SDK 三种使用形态。通过三个可组合的扫描引擎（YARA 规则、LLM 分析、Cisco AI Defense inspect API）检测恶意 MCP 工具，覆盖工具、提示词、资源与服务器指令；另支持 pip-audit 漏洞依赖扫描、VirusTotal 二进制恶意软件检测、Docker 沙箱内 PyPI/npm 包行为分析及源码行为扫描。LLM 与 API 分析器需可选 API key，支持 OAuth 与本地 LLM 端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YARA / LLM / Cisco AI Defense 三引擎可独立或组合使用
- CLI、REST API 服务与 Python SDK 三种运行形态
- 支持 MCP 2.0 协议协商并自动回退 legacy initialize()
- PyPI/npm 包 Docker 沙箱行为分析与 VirusTotal 二进制扫描

## 适用场景

- 扫描本地或远程 MCP 服务器上已注册的工具是否存在恶意行为
- 在 CI/CD 或离线环境中对预生成的 MCP JSON 配置做静态扫描
- 审计机器上 Windsurf/Cursor/Claude/VS Code 等客户端配置里的 MCP 服务器
- 下载 PyPI/npm 包前先在沙箱中做供应链安全检查

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: A Python tool for scanning MCP (Model Context Protocol) servers and tools for potential security findings. The MCP 
> L22: - **Multiple Modes:** Run scanner as a stand-alone CLI tool or REST API server

## 星数曲线

```mermaid
xychart-beta
    title "cisco-ai-defense/mcp-scanner 星数(近 24 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1121 --> 1165
    line [1124, 1125, 1124, 1127, 1128, 1130, 1132, 1131, 1135, 1137, 1136, 1137, 1139, 1140, 1141, 1142, 1144, 1146, 1148, 1149, 1155, 1159, 1160, 1162]
```

2026-11-22 1,124 → 2026-12-21 1,162（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `297894ff98b2` · [字段定义](../../DATASET.md)*
