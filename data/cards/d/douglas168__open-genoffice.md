# douglas168/open-genoffice

⭐ 11 · TypeScript · Apache-2.0 · 推送 2026-08-18 · [GitHub](https://github.com/douglas168/open-genoffice) · 个人维护

**开箱接任意 OpenAI 兼容端点的开源 AI 办公套件**

genspark-ai/genoffice 的 fork，移除云账号要求，默认指向任意 OpenAI 兼容端点（本地 Ollama/LM Studio/vLLM/llama.cpp 或 OpenRouter）。包含文档、表格、演示、PDF、Markdown 六个 Electron 应用，支持 .docx/.xlsx/.pptx 的字节级保真读写与真实 PDF 编辑。每个应用内嵌 AI 面板：块级编辑、快照与 diff、工具调用 agent。不发布预编译安装包，需从源码构建；表格应用额外需要 Rust 工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- .docx/.xlsx/.pptx 字节保持式读写，未改动部分原样保留
- 默认 AI Provider 为 Local/Custom（OpenAI 兼容），base URL/模型/key 均由用户填写
- 块级 AI 编辑带快照与 diff，各应用共享 agent 循环（packages/agent-core）
- 文档编辑完全本地，文件不离开本机

## 适用场景

- 用本地 LLM 离线编辑 Office 文档
- 需要 AI 直接修改 docx/xlsx/pptx 而非聊天建议
- 避免上传文档到云端的使用场景

## 场景标签

 · 领域:办公/桌面工具

## 证据(README 行号)

> L3: **A free, open-source AI Office suite — this fork drops the cloud-account
> L22: Windows, and Linux, built around AI editing as a first-class workflow rather
> L156: **Does GenOffice work offline?**

## 星数曲线

```mermaid
xychart-beta
    title "douglas168/open-genoffice 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-24"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-13 10 → 2026-12-24 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `c26055ee0ca9` · [字段定义](../../DATASET.md)*
