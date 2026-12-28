# agonist/contentbit

⭐ 17 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/agonist/contentbit) · [官网](https://contentbit.dev) · 个人维护

**面向 agent 的 SEO 内容检查 CLI：部署前发现 SEO 与链接问题**

contentbit 提供 CLI 命令：`check` 读取静态构建产出的 HTML，报告 SEO 与链接问题，并将每条发现定位到 Markdown 行、共享模板元素或页面；`context` 向 agent 输出页面或整站上下文，供其在写入或修复前使用。适用于 Astro、Next.js 静态导出、Eleventy 或任意 HTML 文件夹。`check` 出错时退出码为 1，可用于 CI 失败；`init --ci github` 写入 workflow；另提供 studio 本地面板与 typed Markdown blocks（经 React/Astro 渲染）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `check` 将 SEO/链接问题定位到 Markdown 行或模板元素，出错时退出码 1 接入 CI
- `context` 命令向 agent 提供页面级或整站上下文
- SEO contracts 按页面类型声明所需链接与结构并输出给 agent
- `init --ci github` 直接生成 GitHub workflow

## 适用场景

- 静态站点部署前批量检查链接缺失与 SEO 问题
- 让 AI agent 依据 context 与发现码修复内容问题
- 在 CI 流水线中拦截 SEO 不达标的内容

## 场景标签

 · 领域:Web 开发/内容质量工具

## 证据(README 行号)

> L9: **An SEO content check for agents.**
> L13: template element, or a page. `contentbit context` gives an agent a page's
> L37: `check` exits 1 on errors, so the same script fails a CI job. `init --ci github`

## 星数曲线

```mermaid
xychart-beta
    title "agonist/contentbit 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-29 17 → 2026-12-28 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `dddd78f24d48` · [字段定义](../../DATASET.md)*
