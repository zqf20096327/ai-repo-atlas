# openhackai/OpenHack

⭐ 6,163 · TypeScript · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/openhackai/OpenHack) · [官网](https://openhack.com) · 组织维护

**本地运行的 AI 安全扫描器：源码审计与授权 Web 渗透测试**

以 CLI 与浏览器仪表盘形式提供的本地 AI 安全扫描器。源码扫描模式将代码库分片、多轮审查、对候选发现进行反驳与证据判定，确认项附带可自行运行的 proof of concept；渗透测试模式在 Docker 沙箱内对授权的运行中 Web 应用做外部测试，由独立 agent 复现发现。数据保留在本地，扫描内容摘录发送给用户自选的 AI provider；支持花费上限、断点续扫、按严重度过滤与导出给编码 agent。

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

- 源码扫描：多轮审查+发现反驳+证据判定，附 proof of concept
- 渗透测试在 Docker 沙箱运行，每项发现由独立 agent 复现
- 接入 OpenAI/Anthropic/OpenRouter 等 20+ provider 及自定义 OpenAI 兼容端点
- 支持花费上限、扫描暂停/恢复、--json 输出与退出码集成 CI

## 适用场景

- 对自己项目的代码库做 AI 辅助源码安全审查
- 对获得授权的运行中 Web 应用执行渗透测试并复现发现
- 将已验证发现交给编码 agent 修复
- 本地化使用自有 API key 控制扫描成本与数据流向

## 场景标签

`网络安全` `代码审查` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: OpenHack is a local AI security scanner. Connect your AI provider, pick a project or a target, and review findings i
> L11: - **Source scans** map your codebase, review it in focused passes, challenge each candidate finding, and judge the 
> L12: - **Pentests** test a running web app you are authorized to test from a Docker sandbox, reproduce each finding with

## 星数曲线

```mermaid
xychart-beta
    title "openhackai/OpenHack 星数(近 19 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 6560
    line [493, 492, 493, 495, 498, 499, 500, 501, 502, 503, 889, 2068, 2671, 3983, 4828, 5669, 5877, 5951, 6009]
```

2026-11-28 493 → 2026-12-27 6,009（+5,516）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f74d55663907` · [字段定义](../../DATASET.md)*
