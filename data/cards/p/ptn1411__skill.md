# ptn1411/skill

⭐ 334 · Python · 推送 2026-11-28 · [GitHub](https://github.com/ptn1411/skill) · [官网](https://ptn1411.github.io/skill/skill_playbook.html) · 个人维护

**为 AI agent 提供授权范围内软件安全审计的技能与 CLI 工具集**

面向自有或获授权系统的安全分析工具集：包含多目标自动分类编排（IP/URL/CVE/APK/二进制/源码仓库）、按 Passive/active/write 三层授权分级执行，并提供可独立运行的 Python CLI——覆盖密钥扫描、Web/API（REST/GraphQL/JWT）测试、APK 静态分析、SBOM 与供应链审计、Windows 日志排查、CVE 多源情报查询等。输出经 report-schema 校验的 findings.json，带 confirmed/needs_validation/rejected 判定与含清理步骤的 PoC 脚本。技能以 SKILL.md 形式同步到 Gemini CLI、Claude Code 等 agent 配置目录。仅限授权范围内使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 Passive / --authorized --active / --allow-write 三层授权分级编排工作流
- 技能以 SKILL.md 形式同步至 Gemini CLI / Claude Code 等全局配置目录
- findings 经 report-schema.json 校验，verdict 分 confirmed/needs_validation/rejected
- CVE 多源情报查询（CISA KEV、FIRST EPSS、NIST NVD、Exploit-DB）

## 适用场景

- 对自有网站做被动侦察与非破坏性主动扫描
- 为自有 Android APK 做静态权限与泄露密钥检查
- 生成 SBOM 并审计依赖供应链与容器/云配置
- 让 AI agent 按统一契约执行安全审计技能

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: Dự án cung cấp cả hướng dẫn cho AI agent lẫn các CLI Python có thể chạy độc lập. Mọi workflow đều ưu tiên thu thập b
> L40: ### 2. Cài đặt / Đồng bộ Skill vào AI Agent (Gemini CLI, Claude Code, Antigravity)
> L42: Dự án cung cấp sẵn script đồng bộ toàn bộ skill vào thư mục cấu hình toàn cục của các AI agent:

## 星数曲线

```mermaid
xychart-beta
    title "ptn1411/skill 星数(近 17 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30"]
    y-axis "stars" 273 --> 339
    line [316, 318, 320, 321, 322, 278, 322, 324, 326, 328, 327, 328, 329, 332, 333, 334, 334]
```

2026-10-28 316 → 2026-11-30 334（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `0322f7e45b76` · [字段定义](../../DATASET.md)*
