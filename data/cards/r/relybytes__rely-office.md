# relybytes/rely-office

⭐ 3 · Rust · Apache-2.0 · 推送 2026-11-15 · [GitHub](https://github.com/relybytes/rely-office) · [官网](https://relybytes.com) · 组织维护

**嵌入 AI 产品的 Office 编辑器库：读写 docx/xlsx/pptx/ODF**

RelyBytes S.r.l. 维护的 Rust 库，编译为 WebAssembly，在 Node 与浏览器内进程读写、绘制、编辑 Office 文件，无需 Office 套件或外部服务。核心、表格、渲染三个 crate 输出两个 npm 包：后端提供文本抽取、预览、转换；前端提供文档/表格/幻灯片/纯文本四个 React 编辑器及基于 Yjs CRDT 的多人协作。为 AI 产品设计：把文件内容以文本、表格、文档树形式给模型，模型写出真实文件后由人在编辑器中审阅修订。Apache-2.0，React 编辑器附加署名条件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 种格式读取，502 个表格函数
- 无 Office 套件依赖，进程内运行于 Node 18+ 与浏览器
- 四个 React 编辑器与多人协同编辑（Yjs CRDT）
- Limits 输入上限、禁用 unsafe、每周 cargo-fuzz 的不可信文件安全设计

## 适用场景

- 让 AI agent 读取 Word/Excel/PPT 内容作为提示词或检索索引
- 让模型生成真实 docx/xlsx/pptx 文件
- 在网页中嵌入编辑器供用户审阅修订 AI 输出
- 服务器端生成 Office 文件预览、缩略图与格式转换

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L19: **rely-office** is an Office editor to embed in AI products. An assistant or an agent reads Word,
> L24: It reads, draws, edits and writes those files with no office suite anywhere: one Rust library, compiled to WebAssem
> L68:  Three Rust crates, core, sheet and render, compile to three WebAssembly fronts that make two npm packages: @relyby

## 星数曲线

```mermaid
xychart-beta
    title "relybytes/rely-office 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `df6ddd0a28b3` · [字段定义](../../DATASET.md)*
