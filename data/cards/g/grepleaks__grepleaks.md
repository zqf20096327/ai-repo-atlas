# grepleaks/grepleaks

⭐ 44 · TypeScript · NOASSERTION · 推送 2026-11-26 · [GitHub](https://github.com/grepleaks/grepleaks) · [官网](https://grepleaks.com) · 个人维护

**终端里的 AI 渗透测试 agent，面向授权安全测试**

在终端 TUI 中整合对话式 agent、可搜索的 Pentest Tools 目录（130+ skills、900+ tools）与基于 Debian 的 Linux 工具箱。用户描述任务，agent 提议操作并经权限确认后执行，将带证据的发现存入 /engagement/.grepleaks，并提供 SQLi/XSS/SSRF/RCE 等验证 oracle 与 SARIF/HTML/JSON/markdown 报告导出。运行依赖本机 Docker 与 Python 3.10+，模型需 OpenAI 兼容 API（自备 key 或产品 key）。README 标注为 Early preview，原生 Windows/Linux 宿主配对尚待验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- TUI 内整合聊天、工具目录与 Debian Linux 工具箱
- 验证 oracle 确定性复现 SQLi/XSS/SSRF/RCE/路径穿越/IDOR，含带外 collaborator
- 发现以请求/响应证据保存，可导出 markdown、HTML、JSON、SARIF
- 支持 --scope 只读范围文件，越界目标被拒绝

## 适用场景

- 授权渗透测试中让 agent 生成侦察计划并逐步执行
- 分析扫描结果并生成带证据的测试报告
- 在容器内按需安装渗透工具并保存结构化发现

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L8:  An AI pentest agent that lives in your terminal.
> L18: Grepleaks brings a conversational agent, a searchable **Pentest Tools** catalog
> L40: |**Verification oracles**|Reproduce SQLi, XSS, SSRF, RCE, path traversal and IDOR with deterministic checks, plus a

## 星数曲线

```mermaid
xychart-beta
    title "grepleaks/grepleaks 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-11", "2026-12-01"]
    y-axis "stars" 38 --> 45
    line [39, 40, 39, 43, 44, 44]
```

2026-10-29 39 → 2026-12-01 44（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `9a283db699a3` · [字段定义](../../DATASET.md)*
