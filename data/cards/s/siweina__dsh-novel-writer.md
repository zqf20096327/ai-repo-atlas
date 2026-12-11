# siweina/dsh-novel-writer

⭐ 32 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/siweina/dsh-novel-writer) · [官网](https://siweina.github.io/dsh-novel-writer/) · 个人维护 · 中文 README

**给中文网文作者的本地写作工作台：取材、自检、改稿、查伏笔**

为 DSH（DeepSeek Harness）打造并可通过 MCP 接入其他客户端的本地写作工具集，含 22 个工具：动笔前一次取齐上章承接、大纲、人物卡、待回收伏笔与用语规范；写完按六维文笔基线对照原著波动带自检，生成带原句行号的改稿待办；跨章追踪伏笔跨度、人物缺席与大纲偏离；支持 5 套内置题材包及自定义 JSON 包热加载。随包附带 24MB 中文语义模型（bge-small-zh-v1.5）本地推理，零 API 费用；仅面向中文语料，不支持英文作品分析。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- novel_chapter_brief 一次只读取齐 16 项写作输入，缺项写入 degraded
- 六维风格基线与场景分带对照，输出带原句行号的改稿待办
- novel_plot 与 continuity_check 覆盖伏笔跨度、人物缺席、大纲偏离三路哨兵
- 24MB 中文语义模型 WASM 本地推理，正文不出本机

## 适用场景

- 长篇网文续写前取齐上一章承接与伏笔清单
- 新章写完按原著基线做文风自检并按优先级改稿
- 全书层面排查伏笔跨度、人物 OOC 与大纲走偏

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L13: **22 个本地工具，贯通「动笔前取材料 → 写完量化自检 → 按优先级改稿 → 跨章结构体检 → 诊断与清理」完整创作闭环。**
> L14: 随包附带 24 MB 中文语义模型（`bge-small-zh-v1.5`，WASM 本地推理）——**零 API 费用、正文不出本机、只测算与引导而不代写**。
> L94: 包内自带本地 **stdio MCP 服务器**（`mcp/server.mjs`），在 Claude Desktop / Cursor 等客户端的 `claude_desktop_config.json` 或 `mcp.json

## 星数曲线

```mermaid
xychart-beta
    title "siweina/dsh-novel-writer 星数(近 7 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-30", "2026-12-10", "2026-12-11"]
    y-axis "stars" 27 --> 34
    line [28, 29, 31, 32, 33, 32, 32]
```

2026-11-12 28 → 2026-12-11 32（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `0b3150dc990d` · [字段定义](../../DATASET.md)*
