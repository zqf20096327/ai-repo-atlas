# pkill37/gitshaman.com

⭐ 80 · TypeScript · 推送 2026-12-15 · [GitHub](https://github.com/pkill37/gitshaman.com) · [官网](https://gitshaman.com) · 个人维护

**给开发者的源码语义索引与导航工具：网站+CLI+浏览器扩展**

面向大型开源代码库的语义代码导航工具，提供托管网站、本地 CLI 与 Chrome/Firefox 扩展三种形态。核心机制是用 C99 原生索引器配合 Tree-sitter 解析 C/C++/Rust/Go/Python/JS/TS/Java/PHP，构建结构化索引，支持 definition/references/callers/callees 等检索模式，查询结果带源码引用并受 token 预算约束；编译器增强（clangd）默认关闭、属可选。网站静态导出部署在 Cloudflare Pages，索引数据从 R2 读取。限制：原生数据流抽取不可用，歧义接收者不解析。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Tree-sitter 解析 9 种语言，原生索引器输出不可变索引块
- CLI 提供 structural/entities/definition/callers 等 6 种查询模式
- 支持 AOSP/LineageOS/GrapheneOS 等 Android 大型工作区同步索引
- 浏览器扩展可从 GitHub 文件页直接打开 Gitshaman 视图

## 适用场景

- 在线浏览 Linux 内核等大型 C 项目并按符号导航
- 本地 Git 仓库中查找函数定义、调用者与被调用者
- 为 LLM 上下文检索按 token 预算裁剪带引用的源码片段
- 维护 Android 系统级源码工作区的索引与搜索

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L8: Explore source through curated guides, indexed search, Monaco navigation, and entity graphs.
> L86: Tree-sitter parses C, C++, Rust, Go, Python, JavaScript, TypeScript, Java, and PHP; other eligible
> L106: `.gitshamanignore`. Set `analysis.enrichment` to `auto` for optional compiler enrichment;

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `436cde4eeadf` · [字段定义](../../DATASET.md)*
