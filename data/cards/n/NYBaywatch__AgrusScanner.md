# NYBaywatch/AgrusScanner

⭐ 44 · C# · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/NYBaywatch/AgrusScanner) · [官网](https://github.com/NYBaywatch/AgrusScanner/releases/latest) · 个人维护

**扫描局域网发现 AI/ML 服务与 MCP 服务器的 Windows 工具**

用 C#/.NET WPF 编写的网络侦察工具，提供 ping 扫描、TCP 端口扫描与主机名解析；核心是 AI 服务探测——通过 136 条探针定义识别 100+ 种 AI/ML 服务与 MCP 服务器，提取模型名、GPU 信息与容器细节。检测签名与主程序分离，通过签名验证的订阅源自动更新。可作 MCP 服务器运行，让 Claude Code 等 agent 调用扫描工具；另提供无 UI 的跨平台控制台构建与 Docker 镜像。仅支持 Windows 10/11 桌面端。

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

- 136 条探针识别 100+ 种 AI/ML 服务，覆盖 LLM、图像/语音生成、向量库、GPU 基础设施等类别
- 检测签名与主程序分离，经签名验证的订阅源自动更新
- 可作 MCP 服务器运行，向 AI agent 暴露扫描/探测/导出工具
- GUI 与 Docker/stdio 无头 MCP 构建共享同一扫描引擎与工具面

## 适用场景

- 排查内网中未经登记的 LLM 部署与 GPU 基础设施
- 以 MCP 服务器形式让 agent 自动执行网络扫描与主机探测
- 盘点家庭实验室里的自托管 AI 服务与 AI 容器

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: Network reconnaissance tool with deep AI/ML service detection. Scans your network to discover hosts, open ports, an
> L18: It also works as a straightforward network scanner — ping sweeps, port scanning, and hostname resolution are all bu
> L20: It also runs as an MCP server, so AI agents like Claude Code and OpenClaw can use it as a tool — scan networks, pro

## 星数曲线

```mermaid
xychart-beta
    title "NYBaywatch/AgrusScanner 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-29", "2026-12-10", "2026-12-19"]
    y-axis "stars" 40 --> 44
    line [41, 42, 43, 43]
```

2026-11-20 41 → 2026-12-19 43（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `507a47ff930f` · [字段定义](../../DATASET.md)*
