# ZhangShenao/harness9

⭐ 160 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ZhangShenao/harness9) · [官网](https://zhangshenao.github.io/harness9/) · 个人维护 · 中文 README

**Go 开发者的工具调用 Agent 运行时库**

面向 Go 开发者的工具调用 Agent 运行时，提供 SDK、HTTP/SSE 服务器与 macOS 桌面应用三种形态。模型、提示词与工具经 Run/RunStream 执行，支持 context 取消、轮次限制、工具超时与并行调用控制；服务器注册文件、shell 与 web 工具，桌面端默认以 Docker 作为 bash 沙箱后端。MIT 许可，发布 v2.2.0 的 Linux/macOS 二进制与桌面安装包，作者给出 SWE-bench Lite 88.7% 的自评结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SDK/HTTP-SSE 服务器/macOS 桌面应用三种接入形态
- 支持 context 取消、轮次限制、工具超时与并行调用
- 桌面端默认 Docker bash 沙箱，可切换本地执行
- 内置文件、shell、web 默认工具（WithDefaultTools）

## 适用场景

- 在 Go 服务中以 SDK 嵌入工具调用 Agent
- 通过 Web 控制台以 HTTP/SSE 驱动 Agent 会话
- 在 macOS 桌面端进行工具审批与 Plan/Diff 评审

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L11: **A tool-calling agent runtime for Go**
> L33: |Embed in Go|`go get github.com/ZhangShenao/harness9/v2` · SDK guide|You select tools and supply conversation histo

## 星数曲线

```mermaid
xychart-beta
    title "ZhangShenao/harness9 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-23", "2026-12-25", "2026-12-26", "2027-01-01"]
    y-axis "stars" 155 --> 161
    line [156, 158, 159, 158, 160]
```

2026-12-18 156 → 2027-01-01 160（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4eaf81b0993a` · [字段定义](../../DATASET.md)*
