# openhackai/OpenHack

⭐ 889 · TypeScript · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/openhackai/OpenHack) · [官网](https://openhack.com) · 组织维护

**本地 AI 安全扫描工具：审查源码并对授权的 Web 应用做渗透测试**

OpenHack 是运行于本地的 AI 安全扫描器，包含两类扫描：源码审查（映射代码库、分配专项审查、挑战候选发现并判定证据）与针对运行中 Web 应用的渗透测试（在 Docker 沙箱内映射、测试、独立验证发现并编写运行 PoC）。发现、扫描历史与配置保留在本地工作区，仅将所需源码片段发给所选 AI 提供商。通过浏览器仪表盘或终端命令操作，扫描可在 Windows/macOS/Linux 下载的预编译可执行文件上运行；渗透测试需 Docker。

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

- 源码审查流程：代码库映射、专项审查、候选发现挑战与证据判定
- Docker 沙箱渗透测试，含出口代理限制、授权记录与时间/花费限额
- 支持 API key、自定义 OpenAI 兼容端点及 Codex/Claude Code 订阅接入
- 仪表盘汇总发现、严重度、扫描进度，支持部分扫描恢复

## 适用场景

- 对我有权测试的 Web 应用做自动化渗透测试
- 扫描本地项目源码并在仪表盘中核查安全发现
- 通过 OpenRouter/LiteLLM 网关或本地 vLLM/Ollama 模型驱动扫描

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: OpenHack is a local AI security scanner. It reviews source code, and it pentests running web apps you are authorized
> L7: The v2 harness maps your codebase, assigns focused source reviews, challenges candidate findings, and judges the evi
> L121: A pentest tests a running web app from the outside, as an attacker would, inside a Docker sandbox whose only exit 

## 星数曲线

```mermaid
xychart-beta
    title "openhackai/OpenHack 星数(近 16 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19"]
    y-axis "stars" 401 --> 933
    line [445, 446, 474, 491, 492, 493, 492, 493, 495, 498, 499, 500, 501, 502, 503, 889]
```

2026-11-20 445 → 2026-12-19 889（+444）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `bda68fe8dd7f` · [字段定义](../../DATASET.md)*
