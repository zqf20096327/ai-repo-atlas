# nutstore/eo2weave

⭐ 18 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/nutstore/eo2weave) · [官网](https://weave.eo2suite.com) · 组织维护 · 中文 README

**浏览器端本地优先 AI 工作区：多智能体创作与知识管理**

EO2Weave 是浏览器原生的本地优先 AI 创作平台，整合文件工作流、AI 对话、知识库构建与多智能体编排。文件经 File System Access API 显式授权访问，数据存于浏览器 OPFS，无后端与追踪；AI 请求由用户配置的 API Key 从浏览器直连提供商（BYOK）。提供 30+ 智能工具、浏览器内 Pyodide 执行 Python（pandas/numpy/matplotlib）、WebMCP 工具发现，配套 Chrome/Edge 浏览器扩展，并含变更快照与回滚机制。需 Node.js 18+ 与 pnpm 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无后端无追踪：文件、对话与设置存于浏览器 OPFS，AI 请求 BYOK 直连提供商
- 30+ 智能工具与浏览器内 Python 执行（Pyodide，支持 pandas/numpy/matplotlib）
- WebMCP 标准支持：网站可注册 agent 可调用工具，配套浏览器扩展自动发现
- 每次运行的文件变更快照卡片，支持内联 diff 与回滚

## 适用场景

- 在浏览器中对本地代码库进行理解、重构与调试
- 构建可复用项目上下文的知识工作流
- 数据探索、可视化与报告生成
- 通过浏览器扩展进行页面感知问答与网页搜索阅读

## 场景标签

`多智能体` `知识库管理` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L19: EO2Weave is a **local-first AI-native creation platform**. It combines file workflows, AI copilots, knowledge-base 
> L39: - **No Backend, No Tracking**: Files, conversations, and settings live in your browser (OPFS); we collect nothing. 

## 星数曲线

```mermaid
xychart-beta
    title "nutstore/eo2weave 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-31", "2027-01-02"]
    y-axis "stars" 17 --> 20
    line [18, 19, 18, 18]
```

2026-12-03 18 → 2027-01-02 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a42b72cf7189` · [字段定义](../../DATASET.md)*
