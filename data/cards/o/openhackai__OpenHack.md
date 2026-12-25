# openhackai/OpenHack

⭐ 5,877 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/openhackai/OpenHack) · [官网](https://openhack.com) · 组织维护

**本地 AI 安全扫描器：源码审计与授权 Web 渗透测试**

OpenHack 是一个本地运行的 AI 安全工具，做两件事：源码扫描（映射代码库、分配专项审查、质疑候选发现并判定证据，确认项附可自行运行的 PoC）与对运行中 Web 应用的外部渗透测试（在 Docker 沙箱内执行，由独立 agent 复现每条发现）。通过连接 AI provider（API key 或 Codex/Claude Code 订阅）驱动，发现与历史记录保存在本地工作区，无需账号。渗透测试需要 Docker；Linux 构建仅支持 glibc 系统。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 源码扫描：多 agent 审查链（映射、专项审查、质疑、证据判定）并生成可运行 PoC
- 渗透测试在 Docker 沙箱内进行，每条发现由独立 agent 复现
- 支持 API key、Codex/Claude Code 订阅登录及任意 OpenAI 兼容端点
- 浏览器仪表盘：扫描控制、发现汇总、成本估算与支出上限

## 适用场景

- 对自己授权测试的 Web 应用做外部渗透测试
- 对本地代码库进行 AI 辅助的安全扫描与证据核验
- 通过仪表盘用自然语言管理扫描、分诊发现

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L7: OpenHack is a local AI security scanner. It reviews source code, and it pentests running web apps you are authorized
> L13: - **Source scans** map your codebase, assign focused source reviews, challenge each candidate finding, and judge th
> L14: - **Pentests** test a running web app from the outside in a Docker sandbox, have each finding reproduced by a separ

## 星数曲线

```mermaid
xychart-beta
    title "openhackai/OpenHack 星数(近 19 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 0 --> 6415
    line [491, 492, 493, 492, 493, 495, 498, 499, 500, 501, 502, 503, 889, 2068, 2671, 3983, 4828, 5669, 5877]
```

2026-11-26 491 → 2026-12-25 5,877（+5,386）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `25572ddd3ec1` · [字段定义](../../DATASET.md)*
