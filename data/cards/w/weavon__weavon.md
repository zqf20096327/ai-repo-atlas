# weavon/weavon

⭐ 774 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/weavon/weavon) · [官网](https://weavon.org) · 组织维护

**给需要文档转换的开发者的 Pandoc 单二进制替代品**

以 Rust 编写的独立文档转换工具，读取 52 种输入格式、写出 77 种输出格式，通过 `--as-pandoc` 链接或兼容模式以 Pandoc 3.14 的命令行参数运行，官方给出与 Pandoc 基线测试 99.93% 一致的对齐数据。内置 PDF 1.7 生成引擎，无需安装 TeX，支持 Knuth-Plass 断行、CSS Paged Media、PDF/A-2u 与 PDF/UA-1 合规检查，CJK/阿拉伯语等需另装字体包。提供 Lua 5.4 过滤器、citeproc 引用处理、`weavon build` 站点构建、损失内容报告、服务器模式及 Python/Node/C ABI 绑定。TikZ 等复杂 LaTeX 仍需外部引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 8.68 MB 静态二进制，覆盖 52 输入/77 输出格式
- 内置 PDF 引擎，无 TeX 依赖，支持 PDF/A-2u 与 PDF/UA-1
- Pandoc 3.14 兼容模式：66,073/66,119 基线测试通过，Lua 5.4 API 100% 对齐
- 提供 Rust 库、Python/Node/C ABI、GitHub Actions 与 ghcr 容器镜像

## 适用场景

- 把 Markdown 批量转成 HTML、Word、PDF，无需安装 TeX
- 用 `--as-pandoc` 链接替换现有脚本中的 pandoc 命令
- CI 中用 GitHub Actions 步骤或容器镜像做文档构建
- 转换前用 `--loss-report`/`weavon audit` 检查会丢失的内容

## 场景标签

 · 领域:开发者工具/文档处理

## 证据(README 行号)

> L20: Weavon converts Markdown, HTML, Word, LaTeX, and many other document formats.
> L257: In native mode, a `.pdf` output file uses the embedded engine. The engine

## 星数曲线

```mermaid
xychart-beta
    title "weavon/weavon 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 136 --> 832
    line [194, 608, 774, 774]
```

2026-12-05 194 → 2026-12-08 774（+580）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 low · 依据 README sha `cdf79593a642` · [字段定义](../../DATASET.md)*
