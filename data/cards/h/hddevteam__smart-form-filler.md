# hddevteam/smart-form-filler

⭐ 47 · JavaScript · ISC · 推送 2026-12-05 · [GitHub](https://github.com/hddevteam/smart-form-filler) · [官网](https://hddevteam.github.io/smart-form-filler/) · 组织维护 · 中文 README

**浏览器扩展：用 AI 抽取网页数据并自动填写表单**

纯前端（MV3）浏览器扩展，用 TypeScript 编写，从网页抽取结构化数据并以 Raw HTML、清洗 HTML、Markdown 多格式输出，并支持 AI 自动填写表单。AI 服务配置在扩展 Popup UI 中完成：用户填写 Provider（Azure OpenAI 或 Ollama）、Endpoint、API Key、模型名，API Key 加密存于 chrome.storage.local，无服务器参与。构建依赖 Node.js 与 pnpm，产物以开发者模式加载到 Edge/Chrome。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | ISC |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 网页结构化数据抽取与多格式输出（Raw HTML/清洗 HTML/Markdown）
- AI 驱动的自动表单填写
- 支持 Azure OpenAI 与 Ollama 两种 Provider，在 Popup UI 中配置
- API Key 加密存储于 chrome.storage.local，无服务器

## 适用场景

- 在浏览器中自动填写重复性表单
- 从网页抽取结构化数据并导出 Markdown
- 通过本地 Ollama 模型离线处理表单填写

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: A standalone browser extension for intelligent data extraction and form filling using AI technology.
> L51: This extension is pure frontend (MV3). The `backend/` folder is kept only as migration reference and is NOT used at
> L62:  - **Provider**: Choose Azure OpenAI or Ollama

## 星数曲线

```mermaid
xychart-beta
    title "hddevteam/smart-form-filler 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 44 --> 48
    line [45, 47, 47]
```

2026-11-07 45 → 2026-12-07 47（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `06e35e71a666` · [字段定义](../../DATASET.md)*
