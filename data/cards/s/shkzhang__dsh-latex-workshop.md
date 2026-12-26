# shkzhang/dsh-latex-workshop

⭐ 4 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/shkzhang/dsh-latex-workshop) · [官网](https://shkzhang.github.io/dsh-latex-workshop/) · 个人维护 · 中文 README

**DeepSeek Harness 插件：多文件 LaTeX 论文写作工作台**

以 DeepSeek Harness 插件形式分发（dsh plugin add 或 Desktop 图形界面安装），将多文件 LaTeX 工作台搬进宿主：项目文件树、编号大纲、搜索替换、CodeMirror 6 编辑器、PDF.js 预览与三向 SyncTeX 双向定位；LaTeX + Pandoc HTML5 + PDF 三栏联动。AI 侧提供 18 个原生 Agent 工具（编译、读诊断、字数统计、未用引用检查、行内批注）、AI Tab 虚影续写与 58,199 词 ECDICT 离线词典补全；支持全论文快照、语义标签与 LCS 行级差异对比。要求 DeepSeek Harness 0.2.0+ 与 Node.js >= 22.19，TeX Live/Pandoc 由用户自行安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 18 个原生 Agent 工具：AI 可编译论文、读取错误诊断、写行内批注
- 三向 SyncTeX 联动与 LaTex/Pandoc HTML5/PDF.js 三栏视图
- 三层补全：命令参数虚拟提示、ECDICT 5.8 万词离线词典、AI Tab 续写
- 全论文快照、语义标签与 LCS 红绿行级差异及一键回滚

## 适用场景

- 在 DeepSeek Harness 里多文件管理并编译 LaTeX 论文项目
- 让 AI 代为修复编译警告、精简推导并留下行内备注
- 翻译论文段落时保留 KaTeX 公式
- 对比论文历史版本并回滚改动

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L15:  DeepSeek Harness 插件
> L86: 要求 **DeepSeek Harness `0.2.0+`** 与 Node.js `>= 22.19`。详见安装与环境配置文档。

## 星数曲线

```mermaid
xychart-beta
    title "shkzhang/dsh-latex-workshop 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `3dc43a60aa64` · [字段定义](../../DATASET.md)*
