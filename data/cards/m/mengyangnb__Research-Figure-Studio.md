# mengyangnb/Research-Figure-Studio

⭐ 20 · Python · 推送 2026-12-19 · [GitHub](https://github.com/mengyangnb/Research-Figure-Studio) · 个人维护 · 中文 README

**把论文转成可逐格修改的科研框架图的编辑器与 Codex 技能**

面向写好论文的研究者：交给 Codex 一篇论文可生成独立 HTML 方法总览图，也可离线打开编辑器手动修改。图元支持拖动、双击修改单个格子、改公式，选中后可用自然语言修改（经本机 Codex 发起独立请求，使用已有 ChatGPT 登录额度，无需额外 API Key）。离线手改与导出不调用模型。内置 47 个深度学习绘图部件与 14 个基础组件、8 组模板色卡，支持检索插入。导出独立 Python、SVG 与 PDF，Python 导出仅依赖标准库。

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

- 从论文生成可交互 HTML 框架图，并导出独立 Python、SVG、PDF
- 离线编辑器支持逐格修改、拖动模块与撤销，不调用模型
- 内置 47 个深度学习绘图部件与 14 个基础组件，可按关键词或页码检索
- 以 Codex skill 形式安装到 ~/.codex/skills/，自然语言改图无需额外 API Key

## 适用场景

- 为论文方法部分绘制并反复微调框架总览图
- 与合作者共享 SVG、投稿排版用 PDF
- 批量重绘实验示意图时导出 Python 脚本复用

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **把论文画成一张能继续修改的框架图。** 交给 Codex 一篇写好的论文，拿到独立 HTML。拖动模块，改一行公式，双击改一个格子，再导出 Python、SVG 和 PDF。
> L37: 离线手改和导出不调用模型。启动器在本机发起独立的 Codex 请求，使用已有登录和账号额度，不要求额外 API Key，也不会自动继承当前对话。提交前可以检查选区文字、邻近样式和指令。HTML 与 Python 可能保留素材、图层

## 星数曲线

```mermaid
xychart-beta
    title "mengyangnb/Research-Figure-Studio 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 13 --> 21
    line [14, 20]
```

2026-12-21 14 → 2026-12-22 20（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `75146935d079` · [字段定义](../../DATASET.md)*
