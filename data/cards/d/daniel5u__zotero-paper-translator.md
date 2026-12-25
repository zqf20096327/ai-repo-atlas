# daniel5u/zotero-paper-translator

⭐ 18 · JavaScript · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/daniel5u/zotero-paper-translator) · 个人维护 · 中文 README

**Zotero 插件：保留版式地将整篇 PDF 论文翻译成双语 PDF**

运行在 Zotero 7–10 中的翻译插件：在原生 PDF 阅读器中按页码范围、正文或章节发起翻译，解析与排版由 BabelDOC 完成，译文写入保留原版式、公式和图表的双栏 PDF。翻译通过用户自备的 OpenAI 兼容 API 调用，支持自动检测接口的关闭思考字段与输出上限字段、批量翻译队列（含进度、token 用量、暂停/重试）。安装需下载 xpi，插件内部用 uv 自动初始化 Python 3.12 环境（首次约下载 1 GB）；解析加速可选 Apple Core ML 或 NVIDIA GPU，失败回退 CPU。协议 AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 保留原版式、公式和图表的 PDF 翻译输出
- 自动检测 API 的关闭思考字段与输出上限字段
- 批量翻译队列：进度、token 用量、暂停/跳过/重试
- 解析加速支持 Apple Core ML 与 NVIDIA GPU，失败回退 CPU

## 适用场景

- 在 Zotero 文献库里批量翻译外文论文供阅读
- 按章节或段落选择性翻译 PDF 并核对结果
- 用自建的 OpenAI 兼容接口做本地化翻译流程

## 场景标签

`科研工具` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: 一个在原生 PDF 阅读器中选择页面或段落进行文本翻译的 Zotero 插件。
> L5: 这个插件能保留原有版式、公式和图表，只要你有自己的 OpenAI 兼容 API。目前支持 Zotero 7 – 10（在 Zotero 7.0.32 / macOS、Zotero 10.0.7 / macOS 和 Zotero 10
> L20: - 悬停在可翻译段落时会显示淡色背景。在原文段落上右键 →「翻译此段」。结果排版后写入右侧对应位置，已有译文可右键重新翻译。为了提高翻译质量，段落的翻译请求会包含论文标题、当前章节和前后段落的一定上下文。

## 星数曲线

```mermaid
xychart-beta
    title "daniel5u/zotero-paper-translator 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-14", "2026-12-22", "2026-12-25"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-11-26 15 → 2026-12-25 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `321628f377ec` · [字段定义](../../DATASET.md)*
