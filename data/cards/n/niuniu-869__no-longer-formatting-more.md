# niuniu-869/no-longer-formatting-more

⭐ 5 · TypeScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/niuniu-869/no-longer-formatting-more) · 个人维护 · 中文 README

**给毕业生/科研人员的AI论文排版插件：按学校规范产出PDF与Word**

作为 DeepSeek Harness（dsh 0.2.2-rc.5）的插件运行，用户提交论文原稿（docx/doc/Markdown）与学校规范或范文，插件通过多Agent编排调用独立 TypeScript 排版引擎（./nlfm）生成 PDF 定稿与同源可编辑 Word 副本，并用 mutool 逐页实测物理坐标核对格式。提供一键排完、分步交互、只读体检三种模式，以及无界面批处理 CLI。需 Node.js 22+/pnpm 与 Chromium 系浏览器。当前为公测版 v0.1.0-beta.2，README 标注部分特殊版式会进入人工复核清单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三模式工作台：nlfm-auto 一键排版、nlfm-step 分步确认、nlfm-check 只读格式体检
- 独立排版引擎 ./nlfm 可脱离 dsh 运行，含 ingest/label/assemble/render/measure-page 子命令
- 排版结果由 mutool 实测 PDF 物理坐标，格式项按实测证据分三桶报告
- 原稿与中间文件全流程本机落盘，无远程服务器与遥测

## 适用场景

- 按学校学位论文规范把乱排的长论文排成可打印提交的 PDF 定稿
- 交稿前对已排好的 PDF/Word 做逐项格式体检
- 生成可给导师批注微调的同源可编辑 Word 副本

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7:  装进DeepSeek Harness的AI论文排版工作台：交进去乱稿与学校规范，交出来实测精度≤0.02pt、正文一字不改的PDF定稿与可编辑Word。
> L29: > `no-longer-formatting-more`是跑在DeepSeek Harness（`dsh 0.2.2-rc.5`）里的AI论文排版工作台插件。把论文原稿（`docx`/`doc`/Markdown）和学校规范或往
> L187: - **`engine/`（零DSH依赖的独立排版与物理测量引擎`./nlfm`）**：纯TypeScript库与CLI，负责无损读入锁字、不跑宏解析Word分节样式链、二进制OpenType字库表验真、10倍HTML出PDF、

## 星数曲线

```mermaid
xychart-beta
    title "niuniu-869/no-longer-formatting-more 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-05"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-04 5 → 2026-12-05 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `582b60b24c08` · [字段定义](../../DATASET.md)*
