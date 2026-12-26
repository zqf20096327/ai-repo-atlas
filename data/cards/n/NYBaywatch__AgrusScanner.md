# NYBaywatch/AgrusScanner

⭐ 45 · C# · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/NYBaywatch/AgrusScanner) · [官网](https://github.com/NYBaywatch/AgrusScanner/releases/latest) · 个人维护

**给安全团队/IT 管理员扫描网络发现 AI 服务与 MCP 服务器的 Windows 工具**

用 C#/.NET WPF 编写的 Windows 网络侦察工具：提供 ping 扫描、TCP 端口扫描与主机名解析，并在端口扫描之上用服务专属 API 探测提取模型名、版本、GPU 信息与容器详情。检测签名与程序本体分离，通过签名验证的滚动更新源自动更新，内置基线支持离线运行。可下载 MSI 安装包、Microsoft Store 或 winget 获取，要求 Windows 10/11。也可作为 MCP 服务器以 headless 模式运行，供 AI agent 调用扫描工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 149 条探测定义识别 100+ 种 AI/ML 服务与 MCP 服务器
- 检测签名经 CI 签名验证并通过滚动更新源自动推送
- 可作为 MCP 服务器运行，供 Claude Code 等代理调用扫描工具
- 扫描结果导出为 CSV/TXT，提供 AI 扫描预设端口组

## 适用场景

- 排查内网中未登记的 AI/LLM 部署（shadow AI）
- 发现网络中的 GPU 基础设施与推理指标端点
- 通过暴露的 Docker API 枚举 AI 相关容器
- 让 AI 代理以 MCP 工具形式自主执行网络扫描

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: Network reconnaissance tool with deep AI/ML service detection. Scans your network to discover hosts, open ports, an
> L12: Built for security teams, IT admins, and researchers who need visibility into shadow AI, rogue LLM deployments, and
> L20: It also runs as an MCP server, so AI agents like Claude Code and OpenClaw can use it as a tool — scan networks, pro

## 星数曲线

```mermaid
xychart-beta
    title "NYBaywatch/AgrusScanner 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-10", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 40 --> 46
    line [41, 42, 43, 44, 45, 45]
```

2026-11-27 41 → 2026-12-26 45（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `c4954d00c747` · [字段定义](../../DATASET.md)*
