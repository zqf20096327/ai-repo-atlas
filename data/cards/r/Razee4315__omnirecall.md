# Razee4315/omnirecall

⭐ 15 · TypeScript · NOASSERTION · 推送 2026-11-08 · [GitHub](https://github.com/Razee4315/omnirecall) · [官网](https://razee4315.github.io/omnirecall/) · 个人维护

**光标处呼出的桌面 AI 问答应用，可基于本地文档作答**

用 Rust + Tauri 构建的桌面应用：按 Alt+Space 在光标处弹出聊天窗口，支持导入 PDF、Markdown、代码等文档并建立索引，回答基于相关段落生成并标注引用文件。提供五种模型供应商接入（含本地 Ollama）、单条消息切换或多模型对比，聊天/文档/API 密钥均保存在本地。通过 Releases 提供安装包，也可从源码构建；当前支持 Windows 与 Linux，macOS 尚在计划中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Alt+Space 从任意应用唤出光标位置聊天窗口
- 文档索引检索相关段落，回答列出引用文件
- Gemini/OpenAI/Claude/GLM/Ollama 五种接入，单提示对比最多四个模型
- API 密钥存于操作系统凭据管理器

## 适用场景

- 工作时随手提问不打断当前任务
- 让 AI 基于自己的 PDF 和笔记回答问题
- 本地运行模型做离线问答

## 场景标签

`聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L3:  An AI assistant that appears at your cursor, answers from your own files, and gets out of the way.
> L28:  Drop in PDFs, notes, Markdown or code. Large documents are indexed so the relevant passages are found, and each an
> L31:  Gemini, OpenAI, Claude, GLM, or fully local models through Ollama. Switch per message, or compare up to four model

## 星数曲线

```mermaid
xychart-beta
    title "Razee4315/omnirecall 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-23", "2026-12-31"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-02 14 → 2026-12-31 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6670e547ff53` · [字段定义](../../DATASET.md)*
