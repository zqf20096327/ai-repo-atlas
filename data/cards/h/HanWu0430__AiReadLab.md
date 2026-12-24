# HanWu0430/AiReadLab

⭐ 4 · Python · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/HanWu0430/AiReadLab) · 个人维护 · 中文 README

**研究者的本地优先论文阅读与 AI 文献管理桌面工作台**

基于 Tauri + FastAPI + React 构建的桌面应用，覆盖论文发现、文献管理、PDF 精读到成果沉淀的完整流程：聚合 arXiv/OpenAlex 等学术数据源检索论文，导入本地 PDF 与 BibTeX/RIS 等格式，只读同步 Zotero，内置 PDF 阅读器配合可停靠 AI 助手（多会话、流式回复、/digest 等五个学术指令、引用溯源）。数据默认保存在本机，AI 能力需用户自行配置服务商 API Key 或本地 Ollama。提供 macOS Apple Silicon 与 Windows x64 安装包，未签名公证；PDF 阅读与文献整理可独立使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PaperTable 对话式 AI 文献检索与结构化列批量抽取
- PDF 划词翻译、批注与 AI 助手引用溯源跳转原文段落
- 兼容 OpenAI 风格 API 与 Ollama，多 Provider 路由与回退
- 内置学术 Skill 与外部 Skill 导入，带 SHA-256 信任校验

## 适用场景

- 订阅研究方向并持续追踪新论文
- 在 PDF 精读时用 AI 助手问答并核对引用出处
- 从 Zotero/Mendeley 同步并管理已有文献库
- 跨多篇论文生成对比矩阵与阅读报告

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L4:  本地优先的论文发现、文献管理、PDF 精读与 AI 研究桌面工作台。
> L44: 2. **论文发现与 AI 文献检索**：方向订阅追更、快速临时检索，以及对话式 AI 文献检索（PaperTable）——支持多轮调整条件、切换模型、相关性评分、**`+ Add columns` 结构化信息批量抽取**（如 D
> L80: |配置模型|多 Provider 管理、模型列表与连通性测试、`fast / balanced / reasoning` 路由和回退，兼容 OpenAI 风格 API 与 Ollama|

## 星数曲线

```mermaid
xychart-beta
    title "HanWu0430/AiReadLab 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-24"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-18 4 → 2026-12-24 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `45055f0f5a60` · [字段定义](../../DATASET.md)*
