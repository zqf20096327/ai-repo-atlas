# control-theory/gonzo

⭐ 2,805 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/control-theory/gonzo) · [官网](https://www.controltheory.com/gonzo/) · 组织维护

**终端 TUI 实时日志分析工具，附带 AI 洞察**

受 k9s 启发的 Go 语言终端日志分析界面：从 stdin、文件、Kubernetes 集群或 OTLP gRPC/HTTP 接收日志流，自动检测 JSON/logfmt/纯文本格式，提供词频、严重度分布、时间序列等实时图表与正则/属性/严重度过滤。内置嵌入式 Web 仪表盘（Dstl8.Lite，端口 5718）提供 workspaces、严重度热图与 Drain3 模式检测。AI 部分为可选功能：模式检测、异常分析与根因建议，支持配置模型与本地离线模型，快捷键 i 触发分析、c 进入日志详情对话。安装途径包括 go install、Homebrew、二进制下载、Nix 与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时流式分析：stdin/文件/K8s/OTLP gRPC(4317)/HTTP(4318) 多源接入
- 自动检测 JSON、logfmt、纯文本，支持 YAML 自定义日志格式
- 嵌入式 Web 仪表盘（WebSocket 实时更新、Drain3 模式检测、严重度热图）
- AI 分析支持 OpenAI、Claude Code、LM Studio、Ollama 及任意 OpenAI 兼容 API，可本地离线运行

## 适用场景

- 在终端实时跟踪和过滤 Kubernetes pod 日志
- 通过 OTLP 接收 OpenTelemetry Collector 导出的日志
- 用 AI 辅助分析日志中的异常模式与可能的根因
- 在浏览器中以仪表盘形式查看多流日志热图

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L15: A powerful, real-time log analysis terminal UI inspired by k9s. Analyze log streams with beautiful charts, AI-power
> L78: - **AI analysis** - Get intelligent insights about log patterns and anomalies with configurable models
> L114: - **Multiple providers** - Works with OpenAI, Claude Code, LM Studio, Ollama, or any OpenAI-compatible API

## 星数曲线

```mermaid
xychart-beta
    title "control-theory/gonzo 星数(近 17 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-22"]
    y-axis "stars" 2796 --> 2809
    line [2799, 2797, 2798, 2799, 2802, 2803, 2804, 2805, 2804, 2805, 2806, 2807, 2808, 2807, 2806, 2805, 2805]
```

2026-11-23 2,799 → 2026-12-22 2,805（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1baa6164b5e1` · [字段定义](../../DATASET.md)*
