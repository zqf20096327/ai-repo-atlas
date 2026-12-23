# openhackai/OpenHack

⭐ 4,828 · TypeScript · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/openhackai/OpenHack) · [官网](https://openhack.com) · 组织维护

**给安全测试者的本地 AI 代码扫描与 Web 渗透测试工具**

本地运行的 AI 安全扫描器：源码扫描通过映射代码库、分配焦点审查、挑战候选发现并判定证据，确认项附带可运行的 PoC；渗透测试在 Docker 沙箱中从外部测试运行中的 Web 应用，由独立 agent 复现发现并编写运行 PoC。需要连接 AI provider 才能扫描，发现、历史与配置保存在本地工作区，无需账号。macOS/Linux 提供安装脚本与独立可执行文件；Windows 构建暂缓。渗透测试需 Docker，且仅支持 OpenAI、Morph 或 OpenAI 兼容端点。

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

- 源码扫描：发现挑战与证据判定，确认项附 PoC
- Docker 沙箱渗透测试，独立 agent 验证每个发现
- 支持 API key、订阅登录及任意 OpenAI 兼容端点
- 浏览器仪表盘：助手、发现收件箱、扫描成本估算

## 适用场景

- 对已获授权的项目做 AI 辅助源码安全审查
- 对运行中的 Web 应用做沙箱内渗透测试并复现发现
- 本地仪表盘集中管理扫描历史、发现与修复建议

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: OpenHack is a local AI security scanner. It reviews source code, and it pentests running web apps you are authorized
> L11: OpenHack does two things:
> L13: - **Source scans** map your codebase, assign focused source reviews, challenge each candidate finding, and judge th

## 星数曲线

```mermaid
xychart-beta
    title "openhackai/OpenHack 星数(近 19 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 8 --> 5266
    line [446, 474, 491, 492, 493, 492, 493, 495, 498, 499, 500, 501, 502, 503, 889, 2068, 2671, 3983, 4828]
```

2026-11-24 446 → 2026-12-23 4,828（+4,382）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `1029918e1bb7` · [字段定义](../../DATASET.md)*
