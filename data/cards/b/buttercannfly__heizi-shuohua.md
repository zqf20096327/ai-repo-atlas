# buttercannfly/heizi-shuohua

⭐ 6 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/buttercannfly/heizi-shuohua) · [官网](https://heizi-shuohua.pages.dev) · 个人维护 · 中文 README

**让 AI 编码助手只凭证据毒舌审计网站/仓库/代码的 Agent 技能**

一个可装入 Claude Code、Cursor、Codex CLI、Antigravity、OpenClaw 的反谄媚审计技能：自动路由四种模式（web/repo/code/idea），用零依赖的 Node.js ≥18 探针脚本收集 TTFB、CSP/HSTS、缺失 alt、空 catch、无测试文件等证据，输出 P0–P3 判定与 4 个本地产物（报告 md、报纸风 HTML、badge、终端文本）。默认 100% 本地运行，上传分享需显式 --confirm-upload，支持 Cloudflare Pages 自托管分享服务与公开 Hall of Shame 投票墙。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 种自动路由审计模式：web/repo/code/idea，探针脚本零 npm 依赖
- Appeals Court 机制：AI 以证据反驳用户辩解，直至承认 P0 问题
- 默认本地优先：无 --confirm-upload 不上传，内网目标硬拦截，密钥双重脱敏
- 输出报告/报纸卡/徽章/终端文本 4 种本地产物，可选 Cloudflare 自托管分享

## 适用场景

- 上线前让 AI 以黑盒访客视角挑网站的安全头、可访问性与性能问题
- 审计 GitHub 仓库的 README 宣传与源码实际是否一致
- 让 AI 以 file:line 级证据指出本地代码的工程债务
- 压力测试创业 PRD 或落地页文案

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L19: Compatible with **Claude Code / Cursor / Codex CLI / Antigravity / OpenClaw**:
> L87: |**`web`**|Live URL / SaaS|`probe-web.mjs`|Guest UX, TTFB, HSTS/CSP leaks, canonical/`307`/`Soft-404`, broken `og:i
> L128: 1. **Universal Local-First gate across ALL 4 modes**: `web`, `repo`, `code`, and `idea` all stay 100% local by def

## 星数曲线

```mermaid
xychart-beta
    title "buttercannfly/heizi-shuohua 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-18"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-10 5 → 2026-12-18 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `b37fc8f6665a` · [字段定义](../../DATASET.md)*
