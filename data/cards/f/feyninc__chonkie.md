# feyninc/chonkie

⭐ 4,873 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/feyninc/chonkie) · [官网](https://docs.chonkie.ai) · 组织维护

**为 RAG 管道提供轻量文本分块的库**

Chonkie 是一个文本分块（chunking）库，面向构建 RAG 管道的开发者。v2 以约 1-2k 行的 Rust 为核心，提供 token、sentence、recursive、code 四种分块器，默认使用 tokie 分词器（可加载 Hugging Face tokenizer.json），通过 Python、JS/TS 绑定、CLI、HTTP 服务器和 Docker 镜像分发。通过测试套件与 Verus 形式化验证保证重构、偏移、token 计数等性质。v2 移除了语义/神经分块器与集成组件，v1.7 线另行维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种分块器：token/sentence/recursive/code
- Rust 核心 + Python/JS/TS 绑定，跨语言产出相同分块
- 提供 CLI、HTTP 服务器（/v1/chunk、/v1/count）与 Docker 镜像
- 五项保证：重构、偏移、token 计数、可复现性、无损拆分

## 适用场景

- 为 RAG 管道准备文档分块
- 将代码按结构拆分为有意义的块
- 通过 HTTP 服务器在不写代码的情况下分块文本

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L14: _The tiny, fast and correct chunking library that just works_
> L32: **Chonkie** is a chunking library that "**just works**" ✨
> L41: What's gone? 👋 The semantic, neural, slumber, late and other chunkers, which did no better than recursive chunking 

## 星数曲线

```mermaid
xychart-beta
    title "feyninc/chonkie 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 4856 --> 4875
    line [4857, 4858, 4861, 4860, 4861, 4862, 4863, 4864, 4865, 4868, 4870, 4871, 4872, 4873, 4874, 4873, 4873]
```

2026-12-02 4,857 → 2026-12-31 4,873（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `39586890e64c` · [字段定义](../../DATASET.md)*
