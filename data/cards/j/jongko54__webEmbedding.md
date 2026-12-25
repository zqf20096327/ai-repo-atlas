# jongko54/webEmbedding

⭐ 18 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/jongko54/webEmbedding) · 个人维护

**为 AI 编码代理克隆网页的引擎与 MCP 工具**

从 URL 出发克隆网页：在真实 Chrome 中打开页面，生成本地副本（HTML、CSS、字体、图片），并以三个视口的截图、DOM 与计算样式对比生成保真度报告。支持单文件导出、元素级选取、多页文档站点克隆、登录态页面捕获（用户提供会话，不代登录）、以及渲染页向 React 项目的机械转换。通过 npm 安装，以 CLI 或 stdio MCP 服务器两种方式运行，另提供只读的远程托管端点。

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

- Playwright 驱动的实时浏览器捕获：DOM、截图、样式、资产清单、HAR 类网络元数据
- 自校验：截图/DOM/样式相似度与交互状态一致性对比，输出保真度报告
- MCP 服务器与 Claude Code / Codex CLI 市场插件集成
- 确定性 HAR 重放引擎与文件系统异步克隆任务队列

## 适用场景

- 让编码代理获取目标页面可编辑的本地副本作为开发参考
- 为文档站点做本地镜像并保留页面间链接
- 导出自己已登录页面（如仪表盘）的静态快照
- 对克隆结果做响应式视觉回归检查

## 场景标签

`浏览器自动化` `网页抓取` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L5: **webEmbedding clones web pages from their URL, for AI coding agents and for the terminal.** It opens the live page 
> L114: Installing this project adds the `source-first-clone` plugin bundle, the `exact-clone-intake` skill, and the MCP s
> L179: ### Use As An MCP Server

## 星数曲线

```mermaid
xychart-beta
    title "jongko54/webEmbedding 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-11-26 15 → 2026-12-25 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `49a317ee13e0` · [字段定义](../../DATASET.md)*
