# pkill37/gitshaman.com

⭐ 80 · TypeScript · 推送 2026-12-15 · [GitHub](https://github.com/pkill37/gitshaman.com) · [官网](https://gitshaman.com) · 个人维护

**开发者本地 Git 仓库的语义代码浏览与检索 CLI**

由静态优先的 Next.js 源码浏览器与 GitShaman CLI 组成：CLI 对本地 Git 仓库解析源码、构建符号/调用索引，支持 C/C++/Rust/Go/Python/JS/TS/Java/PHP 等 9 种语言，查询返回带来源引用、限定 token 预算的代码片段，并提供本地浏览器工作区（编辑器、搜索、实体图）。默认结构化分析不加载嵌入模型、不发起模型请求；可选通过 Ollama 或 OpenRouter 生成嵌入启用混合检索。构建需 Git、Node.js 22+、C99 编译器与 Make。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C99 索引器解析 9 种语言并构建符号/调用索引
- 查询返回带来源引用并适配 cl100k_base token 预算
- 可选 Ollama/OpenRouter 嵌入启用 hybrid 检索
- viz 命令提供本地浏览器工作区与语义图

## 适用场景

- 在本地大型仓库中检索符号定义、调用者与被调用者
- 为喂给 LLM 的代码上下文按 token 预算截取引用片段
- 浏览 Android（AOSP/LineageOS/GrapheneOS）等平台的源码快照
- 通过 GitHub PR 向公共语料库贡献仓库分析

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L13: Analysis and search are structural by default: they parse source and build symbol/call indexes
> L105: Structural analysis and queries make no provider requests. To enable semantic recall, configure

## 星数曲线

```mermaid
xychart-beta
    title "pkill37/gitshaman.com 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-12-05", "2026-12-12", "2026-12-17"]
    y-axis "stars" 77 --> 81
    line [78, 79, 80, 80]
```

2026-11-18 78 → 2026-12-17 80（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `50f17da448e0` · [字段定义](../../DATASET.md)*
