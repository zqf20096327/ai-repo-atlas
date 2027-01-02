# DsokeyyV/web-vuln-skills

⭐ 90 · Shell · MIT · 推送 2026-12-17 · [GitHub](https://github.com/DsokeyyV/web-vuln-skills) · 个人维护

**授权 Web 渗透测试参考库：21 类漏洞知识与 AI agent 技能文件**

面向授权测试场景的 Web 漏洞利用参考资料库：覆盖 21 个漏洞类别（SQL 注入、XSS、SSRF、请求走私等），每类从原理讲到利用、过滤器/WAF 绕过与缓解修复；另有 8 个攻击链文档、绕过库、payload 卡片、检查清单与报告模板。特色是提供 SKILL.md/AGENTS.md 格式的 AI agent 技能定义与分阶段（phase-gated）工作流文档，供 Claude 类 agent 在授权范围内加载使用。仓库仅含文档与两个 shell 脚本，无安装编译要求，仅限授权测试、CTF 与教育用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 21 个漏洞类别文档，含原理、检测、利用与修复四层
- 8 个攻击链文档（如 SSRF→云接管、SQLi→RCE）
- SKILL.md/AGENTS.md 供 AI agent 加载的技能与运行规则
- checklists/agent-run.md 提供分阶段质量门与授权模板

## 适用场景

- 授权渗透测试时按漏洞类别查阅原理与 payload
- 让 AI agent 按分阶段工作流执行授权范围内的 Web 测试
- 学习 Web 安全从入门到 bug bounty 路径
- CTF 与靶场练习中参考攻击链组合思路

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L1: WEB VULN SKILLS — The Complete Web Exploitation Reference
> L112: |SKILL.md|Ready-to-load skill definition and task routing for an AI agent|
> L121: |scripts/web-recon.sh|First-pass HTTP recon, fingerprinting, and directory discovery|

## 星数曲线

```mermaid
xychart-beta
    title "DsokeyyV/web-vuln-skills 星数(近 13 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 97
    line [11, 40, 69, 74, 78, 79, 80, 83, 84, 87, 89, 90, 90]
```

2026-12-18 11 → 2027-01-02 90（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `495d9eb90802` · [字段定义](../../DATASET.md)*
