# pkill37/gitshaman.com

⭐ 80 · TypeScript · 推送 2026-12-16 · [GitHub](https://github.com/pkill37/gitshaman.com) · [官网](https://gitshaman.com) · 个人维护

**给开发者的语义代码导航与索引检索工具（网站+CLI+浏览器扩展）**

面向源码阅读与检索的代码智能平台：为 Git 仓库建立结构化索引，支持基于 Tree-sitter 的多语言符号解析、定义/引用/调用者/被调用者等查询模式，结果带源码引用并受 token 预算约束。产品形态包括托管站（公共 GitHub 仓库可通过替换 URL 访问）、本地 CLI（init/analyze/query/viz 等 8 个命令）和 Chrome/Firefox 浏览器扩展，本地开发基于 Next.js 静态导出加 Cloudflare Pages/R2 分发。原生索引构建需 C99 编译器与 Make；源码级解析为部分覆盖，原生数据流提取不可用。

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

- Tree-sitter 解析 C/C++/Rust/Go/Python/JS/TS/Java/PHP 的结构索引
- definition/references/callers/callees 等 6 种查询模式，结果带源码引用
- 本地 CLI 与浏览器扩展（DevTools 面板检索已加载源码）
- 支持 AOSP/LineageOS 等大型 Android 工作区的 repo 工具同步与索引

## 适用场景

- 在本地 Git 仓库中按符号与调用关系检索带引用的源码片段
- 通过浏览器扩展在 GitHub 文件页直接跳转 Gitshaman 查看索引
- 自托管浏览 Android 等大型平台的源码、清单与项目级搜索

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L8: Explore source through curated guides, indexed search, Monaco navigation, and entity graphs.
> L10: Analysis and retrieval use native structural indexes.
> L86: Tree-sitter parses C, C++, Rust, Go, Python, JavaScript, TypeScript, Java, and PHP; other eligible

## 星数曲线

```mermaid
xychart-beta
    title "pkill37/gitshaman.com 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-05", "2026-12-12", "2026-12-23"]
    y-axis "stars" 77 --> 81
    line [78, 79, 80, 80]
```

2026-11-24 78 → 2026-12-23 80（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `ea348e7b1f3d` · [字段定义](../../DATASET.md)*
