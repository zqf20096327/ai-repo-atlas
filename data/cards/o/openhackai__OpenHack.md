# openhackai/OpenHack

⭐ 6,701 · TypeScript · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/openhackai/OpenHack) · [官网](https://openhack.com) · 组织维护

**本地 AI 安全扫描工具：扫描代码漏洞并执行授权渗透测试**

OpenHack 是一个本地运行的 AI 安全扫描器，提供两种工作模式：源码扫描通过多阶段代理流程（映射代码库、分轮审查、质疑候选发现、判定证据）产出带概念验证的安全发现；渗透测试在 Docker 沙箱中对授权的运行中 Web 应用进行外部测试，由独立代理复现发现并编写运行 PoC。通过 curl 脚本安装二进制文件，经浏览器仪表盘或 CLI 使用，需接入外部 AI 提供商，数据留在本机，代码只读不执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 源码扫描：代码库映射、分轮审查、独立质疑与证据判定，确认发现附 PoC
- 渗透测试：Docker 沙箱外部测试，独立代理验证发现并运行 PoC
- 支持 OpenAI、Anthropic、OpenRouter 及自定义 OpenAI 兼容端点等多提供商
- 本地运行：代码只读不执行，扫描数据存于 ~/.openhack

## 适用场景

- 对自家代码库做 SAST 安全审查并复核每个发现
- 对已授权的 Web 应用进行自动化渗透测试
- CLI 集成 CI，按 exit code 2 拦截高危发现

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: OpenHack is a local AI security scanner. Connect your AI provider, pick a project or a target, and review findings i
> L11: - **Source scans** map your codebase, review it in focused passes, challenge each candidate finding, and judge the 
> L12: - **Pentests** test a running web app you are authorized to test from a Docker sandbox, reproduce each finding with

## 星数曲线

```mermaid
xychart-beta
    title "openhackai/OpenHack 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 7321
    line [498, 499, 500, 501, 502, 503, 889, 2068, 2671, 3983, 4828, 5669, 5877, 5951, 6009, 6163, 6614, 6663, 6701, 6701]
```

2026-12-04 498 → 2027-01-02 6,701（+6,203）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `14b5d4bc41c7` · [字段定义](../../DATASET.md)*
