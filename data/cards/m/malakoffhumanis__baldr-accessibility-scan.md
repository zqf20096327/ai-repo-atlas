# malakoffhumanis/baldr-accessibility-scan

⭐ 18 · TypeScript · Apache-2.0 · 推送 2026-11-20 · [GitHub](https://github.com/malakoffhumanis/baldr-accessibility-scan) · 组织维护

**给开发与 QA 团队自动化 RGAA/WCAG 网页无障碍审计的工具**

基于 axe-core 与 Puppeteer 的网页无障碍审计工具，通过无头浏览器遍历页面并执行 axe-core 检测，按需用 LLM 补充分析，输出 HTML/JSON/CSV 报告与合规评分。支持多页面用户路径、登录认证（表单/HTTP 弹窗）、Cookie 处理与 CI/CD 集成。以 npm 包发布，提供 CLI（baldr）与带 API key 鉴权的 HTTP API（baldrd）两种形态；static 模式无需 LLM key 即可运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- axe-core 检测 + 可选 LLM 增强，三种分析模式（static/intel/full）
- 自然语言描述元素即可执行点击/填写/悬停等页面交互动作
- 多页面路径审计与登录认证支持，会话缓存约 30 分钟
- CLI 与 HTTP API 双形态，输出 HTML/JSON/CSV 报告与 Prometheus 指标

## 适用场景

- 开发阶段与上线前批量检查页面的 RGAA/WCAG 合规
- 把无障碍审计嵌入 CI/CD 流水线做持续质控
- 审计需要登录态的客户后台或内网应用
- 企业内以 API 方式集中提供无障碍扫描服务

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: BALDR Accessibility Scan est un outil open source permettant d'automatiser les audits d'accessibilité web et d'éval
> L17: **Contrairement aux scanners d'accessibilité traditionnels, BALDR analyse des parcours utilisateurs complets, y com
> L239: |`static`|axe-core seul, sans IA — le plus rapide.|

## 星数曲线

```mermaid
xychart-beta
    title "malakoffhumanis/baldr-accessibility-scan 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-22"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-23 17 → 2026-12-22 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `3ae9f67f9120` · [字段定义](../../DATASET.md)*
