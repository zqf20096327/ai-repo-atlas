# jpoindexter/design-md-extractor

⭐ 77 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/jpoindexter/design-md-extractor) · 个人维护

**从网站提取设计系统为 DESIGN.md、tokens 与 AI 提示词的工具**

用 Playwright 加载目标网站（桌面/平板/手机三种视口），滚动触发懒加载内容、读取计算样式、触发真实 hover/focus 捕获交互状态，按出现频率给 token 置信度分级。每次运行输出 DESIGN.md、evidence.json、tokens.css、Tailwind 主题配置、W3C 格式 design tokens、AI 重建提示词与截图。提供 CLI、本地 GUI 和 MCP server 三种使用方式；全程本地运行，不调用任何 AI 服务、无需 API key。需 Node.js ≥ 18.18 与 Playwright Chromium，从源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Playwright 真实浏览器捕获：三视口加载、触发 hover/focus 采集交互状态
- 输出 W3C Design Tokens、tokens.css、Tailwind 主题配置等多种格式
- 提供 MCP server，使兼容的 AI agent 可直接调用提取管线
- Cookie 文件与持久 Chrome profile 两种方式应对 Cloudflare/登录墙

## 适用场景

- 把自己维护的网站视觉体系整理成设计 tokens 与样式文档
- 为 AI 编码 agent 生成重建/扩展站点样式的提示词
- 从竞品或参考站点收集配色、字体、组件模式作为参考材料

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: Point it at a URL. It loads the site in a real browser across desktop, tablet, and mobile, scrolls to trigger lazy c
> L7: > Fully local. It never calls an AI or needs an API key — the "AI Assistant" picker only chooses which prompt templa

## 星数曲线

```mermaid
xychart-beta
    title "jpoindexter/design-md-extractor 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-09", "2026-12-13", "2026-12-23", "2026-12-24"]
    y-axis "stars" 70 --> 78
    line [71, 73, 74, 75, 76, 77, 77]
```

2026-11-25 71 → 2026-12-24 77（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2a2627543a49` · [字段定义](../../DATASET.md)*
