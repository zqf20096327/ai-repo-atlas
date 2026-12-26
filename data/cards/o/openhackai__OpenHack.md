# openhackai/OpenHack

⭐ 5,951 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/openhackai/OpenHack) · [官网](https://openhack.com) · 组织维护

**本地 AI 安全扫描工具：审源码并测授权的 Web 应用**

OpenHack 是一个本地运行的 AI 安全扫描器，功能分两块：源码扫描（映射代码库、分配审查任务、对候选发现做证据核验并给出可运行的 PoC）与渗透测试（在 Docker 沙箱内从外部测试运行中的 Web 应用，每个发现由独立 agent 复现）。扫描历史、发现与配置保存在本地工作区，无需账号。扫描须连接 AI 提供商，支持 API key、Codex/Claude Code 订阅登录及任意 OpenAI 兼容端点；结果在浏览器仪表盘或终端查看。渗透测试需本机运行 Docker。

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

- 源码扫描：候选发现经独立挑战与证据核验，确认项附可运行的 PoC
- 渗透测试在 Docker 沙箱内进行，每个发现由单独 agent 复现
- 支持 OpenAI/Anthropic API key、Codex/Claude Code 订阅登录、OpenAI 兼容自定义端点（含 vLLM/Ollama/LM Studio 等本地模型服务）
- 所有请求带 X-OpenHack-Engagement 头，便于目标方识别测试流量

## 适用场景

- 对自有代码库做 AI 辅助安全审查并在仪表盘分级处置
- 在授权范围内对运行中的 Web 应用做沙箱化渗透测试
- 用本地模型服务（Ollama/vLLM）驱动扫描以保持数据不出本机

## 场景标签

`网络安全` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: OpenHack is a local AI security scanner. It reviews source code, and it pentests running web apps you are authorized
> L13: - **Source scans** map your codebase, assign focused source reviews, challenge each candidate finding, and judge th
> L95: A custom endpoint is set up in **Settings · Provider**: its name, base URL (usually ending in `/v1`), API (Chat Com

## 星数曲线

```mermaid
xychart-beta
    title "openhackai/OpenHack 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 6496
    line [492, 493, 492, 493, 495, 498, 499, 500, 501, 502, 503, 889, 2068, 2671, 3983, 4828, 5669, 5877, 5951]
```

2026-11-27 492 → 2026-12-26 5,951（+5,459）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `99e07884bd4a` · [字段定义](../../DATASET.md)*
