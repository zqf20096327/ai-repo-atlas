# NYBaywatch/AgrusScanner

⭐ 44 · C# · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/NYBaywatch/AgrusScanner) · [官网](https://github.com/NYBaywatch/AgrusScanner/releases/latest) · 个人维护

**为安全团队扫描内网发现 AI/ML 服务与 MCP 服务器的 Windows 工具**

用 C#/.NET + WPF 编写的 Windows 网络侦察工具，提供 ping 扫描、TCP 端口扫描与主机名解析；在基础扫描之上，通过向发现的服务发送 AI 专用 API 探针，提取模型名称、GPU 信息、容器与版本数据，覆盖 147 个探针定义、100+ 种 AI/ML 服务与 MCP 服务器。检测签名与应用分离，经签名的滚动更新源按周发布并自动生效。也可作为无头 MCP 服务器运行（默认 localhost:8999），供 Claude Code、OpenClaw 等代理调用扫描工具。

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

- 147 个探针定义识别 100+ 种 AI/ML 服务与 MCP 服务器
- 检测签名与应用分离，签名源自动更新且经签名校验
- 可运行于 MCP Server 模式，仅绑定 localhost 并校验 Host 头
- 扫描结果可导出为 CSV/TXT

## 适用场景

- 排查内网中未经登记的 LLM/推理服务与 RAG 平台
- 定位网络中的 GPU 基础设施与推理指标
- 让 AI 代理通过 MCP 协议自主执行网络扫描

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: Network reconnaissance tool with deep AI/ML service detection. Scans your network to discover hosts, open ports, an
> L12: Built for security teams, IT admins, and researchers who need visibility into shadow AI, rogue LLM deployments, and
> L67: - **MCP Server** - Expose scanning tools to AI agents via Model Context Protocol

## 星数曲线

```mermaid
xychart-beta
    title "NYBaywatch/AgrusScanner 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-29", "2026-12-10", "2026-12-20", "2026-12-21"]
    y-axis "stars" 40 --> 45
    line [41, 42, 43, 44, 44]
```

2026-11-22 41 → 2026-12-21 44（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `8ca8eab3b8bb` · [字段定义](../../DATASET.md)*
