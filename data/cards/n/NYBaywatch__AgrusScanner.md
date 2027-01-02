# NYBaywatch/AgrusScanner

⭐ 45 · C# · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/NYBaywatch/AgrusScanner) · [官网](https://github.com/NYBaywatch/AgrusScanner/releases/latest) · 个人维护

**Windows 网络扫描器：发现网内 AI/ML 服务与 MCP 服务器**

用 C#/.NET + WPF 编写的网络侦察工具，提供 ping 扫描、TCP 端口扫描与主机名解析，并在此基础上主动探测已发现服务，识别 100+ 种 AI/ML 服务与 MCP 服务器（模型名、GPU、容器与版本信息）。检测签名与程序本体分离，通过签名验证的滚动源自动更新，内置基线支持离线运行。可作为桌面 GUI 使用，也能以 MCP 服务器模式（Windows 无头或跨平台 Docker/stdio 构建）向 AI agent 暴露扫描工具。面向安全团队、IT 管理员与研究人员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 150 条探测定义识别 100+ AI/ML 服务与 MCP 服务器
- 签名与引擎分离，签名经签名验证后自动滚动更新
- MCP Server 模式（Windows/GUI、跨平台控制台、Docker）向 agent 暴露 scan_network 等工具
- 通过暴露的 Docker API 枚举 AI 容器并发现 NVIDIA DCGM 等 GPU 基础设施

## 适用场景

- 排查内网中未登记的自建 AI/LLM 服务（shadow AI）
- 盘点网络中的 GPU 推理基础设施与 AI 容器
- 让 AI agent 通过 MCP 调用扫描工具自动完成主机探测

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: Network reconnaissance tool with deep AI/ML service detection. Scans your network to discover hosts, open ports, an
> L18: It also works as a straightforward network scanner — ping sweeps, port scanning, and hostname resolution are all bu
> L59: - **MCP Server** - Expose scanning tools to AI agents via Model Context Protocol

## 星数曲线

```mermaid
xychart-beta
    title "NYBaywatch/AgrusScanner 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-20", "2026-12-25", "2027-01-02"]
    y-axis "stars" 41 --> 46
    line [42, 43, 44, 45, 45]
```

2026-12-04 42 → 2027-01-02 45（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `1b35f7c2ed7b` · [字段定义](../../DATASET.md)*
