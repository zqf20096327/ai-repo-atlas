# gorkemio/derkenar

⭐ 3 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/gorkemio/derkenar) · 个人维护

**本地土耳其语课程笔记工作室：PDF 转可读、可引用页码问答、可听播客**

面向土耳其语学习者的本地课程笔记工具：上传 PDF（最多 20 页）、笔记本照片、Markdown 或纯文本后，按页抽取文本与 SVG 图形，基于文档段落生成带字母引用的流式问答，引用悬停可定位到原页段落；并可生成双人对话播客或单音频摘要，配滚动字幕的收听室。通过 EVREN LLM Gateway 调用 OCR、嵌入、重排、聊天与语音模型，数据存于 Node 内置 node:sqlite 的本地数据库，仅 EVREN API 出站。无身份验证，默认仅监听 127.0.0.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PDF/照片按页抽取文本，SVG 图形就地保留
- 带页码/段落引用的流式问答与个人笔记留存
- 双主持人对话播客与滚动字幕收听室，纯 TypeScript 合并 WAV
- ⌘K 跨全部文档的语义搜索并映射到段落

## 适用场景

- 把课程讲义整理成可问答、可定位原文的阅读材料
- 为学习笔记生成双人对话播客用来听复习
- 跨多份笔记做语义检索并跳转到相关段落

## 场景标签

`文档问答` `知识库管理` `语义搜索` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L4:  PDF'leri ve defter fotoğraflarını okunabilir, sayfa atıflı sorgulanabilir ve dinlenebilir hâle getiren, yerelde çal
> L77: Derkenar, EVREN LLM Gateway üzerinden sunulan açık modelleri bir araya getirir:
> L91: |Yanıt ve senaryo|`gemma-4-31b` (hızlı), `glm-5.3` (derin)|`POST /v1/chat/completions`|

## 星数曲线

```mermaid
xychart-beta
    title "gorkemio/derkenar 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-11"]
    y-axis "stars" 2 --> 5
    line [4, 3, 3]
```

2026-12-02 4 → 2026-12-11 3（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `e92c81ea70c6` · [字段定义](../../DATASET.md)*
