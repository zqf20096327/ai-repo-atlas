# microsoft/apm

⭐ 4,526 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/microsoft/apm) · [官网](https://microsoft.github.io/apm/) · 组织维护

**面向编码 agent 供应链的依赖管理器**

APM 把 agent 加载的 skills、plugins、MCP servers 等当作依赖管理：用一个 apm.yml 清单声明，apm install 按各 harness（Claude Code、GitHub Copilot、Cursor、Codex 等）的自身格式写入配置，并用 apm.lock.yaml 记录 commit 与 SHA-256 哈希以保证可复现与完整性校验。提供传递依赖解析、漂移检测、隐藏 Unicode 内容扫描、组织级策略（apm-policy.yml）与 CI 门禁。面向在团队/组织规模运行编码 agent 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个清单声明、按各 harness 自身格式写入，支持 9 种编码 agent 工具
- 锁文件记录 commit 与 SHA-256 哈希，支持 --frozen 可复现安装与漂移检测
- 安装时扫描隐藏 Unicode 指令注入字符并阻断高危发现
- 组织级 apm-policy.yml 策略与 apm audit --ci PR 门禁，支持 CycloneDX/SPDX 导出

## 适用场景

- 团队统一管理各仓库中 agent 的 skills 与 MCP server 配置
- 在 CI 中校验 agent 依赖与锁文件一致，防止配置漂移
- 企业通过自建 marketplace 发布经审批的 agent 能力包

## 场景标签

 · 领域:AI 开发工具链/依赖管理

## 证据(README 行号)

> L3: **An open-source, community-driven dependency manager for the agent supply chain.**
> L18: **APM treats them as dependencies.** Declare them once in `apm.yml`. `apm install` writes each one in every harness
> L86: Teams that run coding agents at scale end up building the same thing: a central team publishes approved skills, plu

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/apm 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 4075 --> 4567
    line [4116, 4293, 4337, 4354, 4362, 4369, 4377, 4386, 4394, 4401, 4413, 4424, 4428, 4434, 4440, 4452, 4456, 4463, 4467, 4480, 4490, 4496, 4512, 4523, 4524, 4526, 4526]
```

2026-11-07 4,116 → 2026-12-08 4,526（+410）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `d3b4d965b3a9` · [字段定义](../../DATASET.md)*
