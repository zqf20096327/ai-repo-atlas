# Muanyan-mjq/zotero-interlinear

⭐ 119 · TypeScript · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/Muanyan-mjq/zotero-interlinear) · 个人维护 · 中文 README

**Zotero 双语逐段对照阅读插件：原文下方即时显示译文**

面向用 Zotero 10/11 桌面版阅读外文论文的用户，在 PDF 阅读模式下为每个段落获取译文并渲染在原文下方。提供五种翻译后端（免费 Google/MyMemory/Edge/LibreTranslate，以及 OpenAI 兼容端点、Claude、Gemini、Ollama）、四种排版布局、术语表注入、LLM 阅读问答侧栏、双语 PDF 导出、翻译缓存与逐段重试。API 密钥经操作系统密钥库加密存储；需重启 Zotero 完成安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐段对照阅读，支持四种布局与链接高亮/双栏联动滚动
- 五类翻译后端可配置，免费 Google 翻译无需 API key，多池自动轮换与限速
- 术语表 CSV/TSV 导入导出并注入 LLM 提示与后处理替换
- 双语可检索 PDF 导出；API key 经 macOS Keychain/Windows DPAPI/Linux libsecret 加密

## 适用场景

- 在 Zotero 中逐段阅读外文论文并即时对照译文
- 接入本地 Ollama 模型翻译敏感文档
- 用术语表统一领域术语的机器翻译译法
- 导出双语对照 PDF 附回文献条目

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: Read foreign-language papers in Zotero 10 with a translation under every paragraph.
> L13: - **Five built-in translation services.** Free Google Translate works out of the box with no API key (rotating seve

## 星数曲线

```mermaid
xychart-beta
    title "Muanyan-mjq/zotero-interlinear 星数(近 19 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10"]
    y-axis "stars" 7 --> 129
    line [17, 44, 65, 69, 73, 75, 79, 85, 88, 92, 98, 100, 107, 109, 111, 114, 117, 119, 119]
```

2026-11-11 17 → 2026-12-10 119（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `37c3d202e69f` · [字段定义](../../DATASET.md)*
