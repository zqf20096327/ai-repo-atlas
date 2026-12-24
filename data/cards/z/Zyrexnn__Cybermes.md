# Zyrexnn/Cybermes

⭐ 1,123 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Zyrexnn/Cybermes) · 个人维护

**给安全研究者用的自主渗透测试与漏洞赏金自动化 Agent 框架**

面向授权漏洞赏金、侦察、漏洞研究与结构化报告的攻击性安全自动化框架，提供两种工作流：内置 Hermes Agent 的自主 CLI 模式（编排 subfinder/httpx/katana/ffuf 等工具、smart_pipe 流过滤、PoC 验证门、PDF/HTML 报告生成），以及原生 Go MCP 服务器模式，向 Cursor、Claude Desktop 等 AI 客户端暴露 10+ 安全工具与 200+ 攻防 playbook。要求授权使用；安装支持 npx/npm、源码脚本、Docker，含 doctor.py 环境自检修复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 Go MCP 服务器（cybermes-mcp）向多款 AI 客户端暴露 10+ 安全工具
- Hermes Agent 自主编排侦察工具链并经 PoC 验证门记录发现
- smart_pipe 流过滤只向 LLM 上下文推送高信号输出
- 离线知识库覆盖 200+ SOP playbook，亚 50ms 检索

## 适用场景

- 授权漏洞赏金项目中的自动化侦察与漏洞验证
- 在 AI 编辑器中通过 MCP 调用安全工具与 playbook
- CI/CD 无头流水线中批量运行目标评估
- 自动生成 Markdown/HTML/PDF 多格式评估报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L18:  Cybermes is an offensive security assistant and automation framework designed for authorized bug bounty hunting, r
> L139: 1. **Autonomous Hermes CLI Workflow**: Fully autonomous terminal/headless execution where the local Hermes engine 
> L167: In the MCP workflow, **Cybermes operates as a native JSON-RPC 2.0 server (`cybermes-mcp`)** providing specialized 

## 星数曲线

```mermaid
xychart-beta
    title "Zyrexnn/Cybermes 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1056 --> 1129
    line [1062, 1069, 1073, 1076, 1077, 1079, 1080, 1085, 1090, 1093, 1094, 1098, 1101, 1103, 1107, 1109, 1110, 1111, 1112, 1114, 1118, 1120, 1122, 1123, 1123]
```

2026-11-25 1,062 → 2026-12-24 1,123（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `b818346c75d5` · [字段定义](../../DATASET.md)*
