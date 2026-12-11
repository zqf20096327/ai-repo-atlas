# NYBaywatch/AgrusScanner

⭐ 43 · C# · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/NYBaywatch/AgrusScanner) · [官网](https://github.com/NYBaywatch/AgrusScanner/releases/latest) · 个人维护

**扫描局域网发现未登记 AI 服务与 MCP 服务器的 Windows 工具**

面向安全团队、IT 管理员与研究者的 Windows 网络侦察工具：内置 ping 扫描、TCP 端口扫描与主机名解析，并通过 135 条探测定义识别 100+ AI/ML 服务与 MCP 服务器（本地推理引擎、图像/语音生成、RAG 平台、向量库、GPU 导出器等），主动调用服务 API 提取模型名、版本、GPU 与容器信息。检测签名经签名 feed 自动更新，可离线使用内置基线。另可作 MCP 服务器运行，供 AI agent 调用扫描工具。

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

- 135 条探测定义识别 100+ AI/ML 服务与 MCP 服务器，含模型名/GPU/容器信息提取
- 签名与应用分离，经签名 feed 每周自动更新，支持自动/通知/关闭三种模式
- 提供 WPF GUI 与无头 MCP Server（stdio/Streamable HTTP）两种运行形态
- 扫描结果可导出为 CSV/TXT/JSON

## 适用场景

- 排查公司内网中未报备的 LLM 部署与自托管 AI 服务
- 发现家庭实验室/工作站的 GPU 基础设施与推理端点
- 让 Claude Code 等 agent 通过 MCP 自动执行网络扫描
- 作为常规网络扫描器做 ping 扫描与端口探测

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: Network reconnaissance tool with deep AI/ML service detection. Scans your network to discover hosts, open ports, an
> L18: It also works as a straightforward network scanner — ping sweeps, port scanning, and hostname resolution are all bu
> L64: - **MCP Server** - Expose scanning tools to AI agents via Model Context Protocol

## 星数曲线

```mermaid
xychart-beta
    title "NYBaywatch/AgrusScanner 星数(近 5 点)"
    x-axis ["2026-11-12", "2026-11-16", "2026-11-29", "2026-12-10", "2026-12-11"]
    y-axis "stars" 39 --> 44
    line [40, 41, 42, 43, 43]
```

2026-11-12 40 → 2026-12-11 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `6d780456e505` · [字段定义](../../DATASET.md)*
