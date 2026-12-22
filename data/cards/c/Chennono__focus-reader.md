# Chennono/focus-reader

⭐ 3 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Chennono/focus-reader) · 个人维护 · 中文 README

**给科研者的本地 PDF 精读器：逐句聚焦、Zotero 同步、AI 释读**

本地运行的学术论文精读阅读器：以句子为单位的聚焦模式（键盘、点击、触控板或自动播放驱动，支持双栏排版），高亮、批注与便签写入 PDF，并与 Zotero 7 双向同步。选中词语或段落可调用 AI 做语境翻译或提问，支持订阅账号或 API key 多种接入方式，密钥仅存本机。另提供文献综述阅读矩阵、期刊排名列表 CSV 导入、手机离线阅读与本地 HTTP 服务（仅监听 127.0.0.1）。面向经济学、管理学与社会学等领域的文献精读与综述场景，需 Node.js 20+，提供三平台安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐句聚焦阅读模式，支持双栏排版与自动播放
- 选中段落 AI 翻译/提问，可用 Claude/ChatGPT 订阅或 DeepSeek、Ollama 等多种后端
- 高亮批注写入 PDF 并与 Zotero 7 双向同步
- 文献综述阅读矩阵：自定义列由 AI 填充，支持期刊排名 CSV 导入

## 适用场景

- 逐句精读英文论文并随时查词释义
- 把精读批注与 Zotero 文献库双向同步
- 用阅读矩阵横向比较多篇文献做综述
- 手机离线阅读并把找到的 PDF 存入 Zotero

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **Read papers one sentence at a time.** A local PDF reader for close reading: it frames the sentence you're on and f
> L14: - **Translate and ask AI**: select a word or passage for a translation in context, or ask a question about it. Work

## 星数曲线

```mermaid
xychart-beta
    title "Chennono/focus-reader 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `cbdc29064f8c` · [字段定义](../../DATASET.md)*
