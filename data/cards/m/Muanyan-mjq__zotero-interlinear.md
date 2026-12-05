# Muanyan-mjq/zotero-interlinear

⭐ 117 · TypeScript · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/Muanyan-mjq/zotero-interlinear) · 个人维护 · 中文 README

**Zotero 双语逐段对照阅读插件，翻译服务可自选**

面向 Zotero 10/11 桌面版 PDF 阅读器的插件：接入阅读模式，按结构化段落获取译文并渲染在原文下方，支持四种版式、双栏联动滚动、公式/代码保护、术语表注入与替换、按段落随读随译、全文翻译的并发与限流控制、翻译缓存，以及双语 PDF 导出与阅读助手聊天侧栏。翻译服务支持免 key 的免费通道与 OpenAI 兼容端点、Anthropic、Gemini、Ollama；API key 经操作系统密钥库加密存储。安装方式为从 Releases 下载 .xpi 后在 Zotero 内安装并重启。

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

- 逐段对照渲染，四种版式与双栏联动滚动
- 五个内置翻译服务，免费通道免 key 可用，支持 Ollama 本地模型
- 术语表 CSV/TSV 导入导出，注入 LLM 提示并作译文后处理替换
- API key 经 OS 密钥库加密（Keychain/DPAPI/libsecret）

## 适用场景

- 在 Zotero 里逐段阅读外文论文，不用切换翻译工具
- 用本地 Ollama 模型翻译敏感文档
- 导出可搜索的双语 PDF 存入文献库
- 用术语表统一论文中专业术语的译法

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: Read foreign-language papers in Zotero 10 with a translation under every paragraph.
> L13: - **Five built-in translation services.** Free Google Translate works out of the box with no API key (rotating seve

## 星数曲线

```mermaid
xychart-beta
    title "Muanyan-mjq/zotero-interlinear 星数(近 18 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 7 --> 127
    line [17, 44, 65, 69, 73, 75, 79, 85, 88, 92, 98, 100, 107, 109, 111, 114, 117, 117]
```

2026-11-11 17 → 2026-12-05 117（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `fe6c441eaaac` · [字段定义](../../DATASET.md)*
