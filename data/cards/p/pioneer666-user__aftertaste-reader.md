# pioneer666-user/aftertaste-reader

⭐ 14 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/pioneer666-user/aftertaste-reader) · 个人维护 · 中文 README

**开发者用 AI 生成可交互代码走读图，追踪一次输入的执行路径**

将关于 Git 项目的一个问题转化为交互式代码走读（walkthrough）：由用户的 AI 阅读本地文件与运行终端命令生成节点图，读者沿一次输入跨文件、跨分支追踪，并在节点旁打开指向固定 commit 的源码行。以 npm 包分发，含 CLI 与内置 Marked 示例走读（中文文本）；走读与阅读记录存于项目内，读取器从锚定的 Git commit 加载源码。生成走读需另行配置能操作本地文件的 AI，源码在生成期间的处理方式由用户的 AI 宿主决定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 生成走读图，读者沿输入卡片逐步追踪到 br token 等结果
- 源码引用指向固定 commit，读取器从 pinned commit 加载
- 内置 Marked v15.0.12 双走读示例（主路径 + GFM 深入），文本为中文
- 提供 SKILL.md 指令路径与可改写提示词，供自有项目生成走读

## 适用场景

- 想知道同一请求提交两次时第二次是否写库，让 AI 生成走读来定位判定代码
- 阅读 Markdown 解析器等库时沿具体输入逐步理解词法规则走向
- 团队内以固定 commit 的走读图做代码讲解与分享

## 场景标签

 · 领域:开发者工具/代码理解

## 证据(README 行号)

> L5: Aftertaste turns a question about a Git project into an interactive code walkthrough. Your AI builds the graph. You 
> L15: Have Node.js **24.x**, npm and Git **2.45 or later** on your PATH. The Marked example comes ready to read. To creat

## 星数曲线

```mermaid
xychart-beta
    title "pioneer666-user/aftertaste-reader 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-09", "2027-01-02"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-04 13 → 2027-01-02 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `bd31cf0ff000` · [字段定义](../../DATASET.md)*
