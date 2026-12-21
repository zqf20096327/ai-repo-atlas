# openhackai/OpenHack

⭐ 2,671 · TypeScript · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/openhackai/OpenHack) · [官网](https://openhack.com) · 组织维护

**本地运行的 AI 代码审计与 Web 渗透测试工具**

OpenHack 是一个在本地运行的 AI 安全扫描工具：对源码执行结构化扫描（映射代码库、分配专项审查、由独立环节挑战候选发现并判定证据），并在 Docker 沙箱中对运行中的 Web 应用做外部渗透测试，每个发现由单独 agent 复现并生成可运行的 PoC。需要连接 AI 提供商（API key 或 Codex/Claude Code 订阅登录）才能扫描；扫描历史、发现与配置保留在本地工作区，无需账号。提供浏览器仪表盘与终端使用方式；macOS/Linux 提供签名安装包，Windows 版暂缓发布；渗透测试依赖 Docker。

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

- 源码扫描：多 agent 审查、证据判定、附可运行 PoC
- 渗透测试在 Docker 沙箱内运行，发现由独立 agent 复现
- 支持 API key、自定义 OpenAI 兼容端点及 Codex/Claude Code 订阅接入
- 仪表盘含 Assistant、发现收件箱、扫描成本估算与花费上限

## 适用场景

- 对授权项目做自动化源码安全审查并人工复核发现
- 对运行中的 Web 应用开展带授权记录的渗透测试
- 通过本地仪表盘统一管理扫描历史与验证过的发现

## 场景标签

`网络安全` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L3: OpenHack is a local AI security scanner. It reviews source code, and it pentests running web apps you are authorized
> L9: - **Source scans** map your codebase, assign focused source reviews, challenge each candidate finding, and judge the
> L10: - **Pentests** test a running web app from the outside in a Docker sandbox, have each finding reproduced by a separ

## 星数曲线

```mermaid
xychart-beta
    title "openhackai/OpenHack 星数(近 18 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 223 --> 2893
    line [445, 446, 474, 491, 492, 493, 492, 493, 495, 498, 499, 500, 501, 502, 503, 889, 2068, 2671]
```

2026-11-22 445 → 2026-12-21 2,671（+2,226）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `7a93fda2d8dd` · [字段定义](../../DATASET.md)*
