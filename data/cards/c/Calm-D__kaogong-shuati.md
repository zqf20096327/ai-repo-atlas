# Calm-D/kaogong-shuati

⭐ 3 · JavaScript · MIT · 推送 2026-11-04 · [GitHub](https://github.com/Calm-D/kaogong-shuati) · 个人维护 · 中文 README

**考公/事业编备考者的本地刷题系统，含 5 个 AI 智能体**

零第三方运行时依赖的 Node 全栈刷题系统：后端只用 Node 内置模块（node:http、node:sqlite），本地 SQLite 存题库与做题记录，FTS5 trigram 建全文检索索引，同一套代码经 Capacitor 打包为 Android App。提供行测解析、申论批改、识图转写、学习顾问、题目解析 5 个可插拔 AI 智能体，配置存 SQLite 并带提示词版本回滚；支持文本/Excel/PDF 图片三种导题方式。仓库只含代码不含题库，需自行导入题目；要求 Node ≥ 22.5。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零运行时依赖后端，node server.mjs 一次启动
- 5 个可插拔 AI 智能体，支持 SKILL.md 技能包注入提示词
- SQLite FTS5 trigram 全文检索，中文免分词
- Web 与 Android（Capacitor）同源，数据全部本地文件

## 适用场景

- 离线管理自己的考公题库并按知识点树刷题
- 用 AI 智能体做行测解析和申论批改
- 接入自选的云端或本地模型，数据不出本机

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L3: 一套自用的备考刷题系统：**零第三方运行时依赖的 Node 后端 + 本地 SQLite 题库 + 可插拔 AI 智能体**，同一套代码同时服务浏览器与 Android（Capacitor）。
> L13: - **5 个 AI 智能体**：行测解析、申论批改、识图转写（多模态）、学习进度顾问、题目导入解析；配置存 SQLite，改完即生效，提示词带版本历史可回滚

## 星数曲线

```mermaid
xychart-beta
    title "Calm-D/kaogong-shuati 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-05"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-05 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `eb79489ef86c` · [字段定义](../../DATASET.md)*
