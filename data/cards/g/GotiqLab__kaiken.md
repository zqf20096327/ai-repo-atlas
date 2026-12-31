# GotiqLab/kaiken

⭐ 11 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/GotiqLab/kaiken) · [官网](https://gotiq.co) · 组织维护 · 中文 README

**给 AI 编码代理做授权渗透测试的安全测试框架**

Kaiken 是开源自主安全测试代理框架，面向渗透测试与漏洞赏金场景：将任务交给 Claude Code、Cursor 等 AI 编码代理驱动，覆盖 Web 应用、API 及 LLM/Agent/MCP 服务器目标。核心机制是八阶段 case 流程与纯代码安全门（33 项 gate 检查），要求发现附带记录的攻击证据，重测须由工具自身执行，未证实的发现无法通过。提供 54 个 MCP 工具、56 个技能包、多种格式报告及可选 Docker 沙箱。当前为 alpha（v0.8.0）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 八阶段 case 流程，每阶段有纯代码实现的 gate 检查（33 项）
- 54 个 MCP 工具与 56 个按需加载的技能包
- 报告支持 Markdown/HTML/JSON/CSV/SARIF 格式
- 只读默认，主动与写入测试需人工批准

## 适用场景

- 渗透测试人员让 AI 代理产出带证据的漏洞发现
- 漏洞赏金猎人对授权目标做带复现证明的测试
- AppSec 工程师在 CI 中运行扫描并按退出码阻断
- 验证修复是否真正阻断攻击及其变体

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9: **Kaiken is an open-source, autonomous security-testing agent for authorized pentesting and bug bounty.** Give it to
> L11: For pentesters, bug bounty hunters and AppSec engineers who drive an AI agent and want findings they can trust. It 
> L47: - **54 MCP tools** for your agent: scoped requests, crawling, API maps, code-decided checks, retests and reports.

## 星数曲线

```mermaid
xychart-beta
    title "GotiqLab/kaiken 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 8 --> 12
    line [9, 10, 11, 11]
```

2026-12-27 9 → 2026-12-31 11（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4fa4bb6d5d34` · [字段定义](../../DATASET.md)*
