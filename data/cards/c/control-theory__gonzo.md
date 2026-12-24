# control-theory/gonzo

⭐ 2,806 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/control-theory/gonzo) · [官网](https://www.controltheory.com/gonzo/) · 组织维护

**面向开发者的终端实时日志分析 TUI，附 AI 洞察**

受 k9s 启发的 Go 编写终端日志分析界面：从 stdin、文件、网络或 Kubernetes 集群实时接收日志流，自动识别 JSON/logfmt/纯文本格式并支持 YAML 自定义格式；内置 gRPC/HTTP 的 OTLP 接收器可接收 OpenTelemetry 日志。仪表盘提供词频、严重度分布、时序图表与热力图，支持正则/属性/严重度过滤。AI 部分为可配置模型（GPT-4、Claude 系列、Ollama 本地模型等）的模式检测、异常分析与对话。另内嵌浏览器端 Dstl8.Lite 仪表盘。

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

- 实时日志流：stdin/文件/网络/Kubernetes pod 日志，自动格式检测
- 内置 OTLP gRPC(4317)/HTTP(4318) 接收器，可直接对接 OpenTelemetry Collector
- YAML 自定义日志格式：字段映射、批量展开、嵌套提取、正则解析
- 可配置 AI 模型与多 provider，支持本地模型完全离线运行

## 适用场景

- 在终端实时观察 Kubernetes 集群 pod 日志并按 namespace/pod 过滤
- 用 OTLP 把应用日志直接推送到本地仪表盘分析
- 用 AI 辅助定位日志中的异常模式与根因
- 用内嵌 Web 仪表盘做严重度热力图与模式分析

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: # Gonzo - The Go based TUI for log analysis
> L15: A powerful, real-time log analysis terminal UI inspired by k9s. Analyze log streams with beautiful charts, AI-power
> L110: - **Pattern detection** - Automatically identify recurring issues

## 星数曲线

```mermaid
xychart-beta
    title "control-theory/gonzo 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2796 --> 2809
    line [2799, 2797, 2798, 2799, 2802, 2803, 2804, 2805, 2804, 2805, 2806, 2807, 2808, 2807, 2806, 2805, 2806, 2806]
```

2026-11-25 2,799 → 2026-12-24 2,806（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `68d4b9d1bf43` · [字段定义](../../DATASET.md)*
