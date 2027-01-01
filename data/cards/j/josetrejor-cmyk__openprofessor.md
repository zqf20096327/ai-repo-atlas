# josetrejor-cmyk/openprofessor

⭐ 3 · JavaScript · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/josetrejor-cmyk/openprofessor) · [官网](https://openprofessor.org/) · 个人维护

**开源苏格拉底式 AI 导师：把主题变成学习路径并要求逐点证明掌握**

以纯静态页面（HTML/CSS/JS，无构建步骤）运行的 AI 辅导应用：输入想学的内容或附加自己的笔记后，生成学习路径，按短步骤讲解，并以新情境的检查题与迁移题要求学习者证明掌握，错误答案给一条苏格拉底式提示。支持 PDF/文本/Markdown 材料出题、间隔复习、音频课程、英文与西班牙文界面。无服务器无账号，进度存于浏览器；需自行接入模型 API 或本地运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种学习方式：快速会话、4 级制导课程、按认证大纲构建的备考路径
- 表格题由应用自行计算答案，数字与算式在展示前重算校验
- 接入多个模型服务与本地运行时，支持三级模型分层（Quick/Standard/Maximum）
- 无后端，API key 与进度仅存于浏览器，备份为单个 JSON 文件

## 适用场景

- 自学一个新主题并获得逐步讲解与掌握验证
- 附加自己的 PDF/笔记，只依据该材料出题并给出页码引用
- 按职业认证公布的大纲构建备考课程与模拟考试
- 在本地用 Ollama/LM Studio 离线运行辅导

## 场景标签

 · 领域:教育/学习工具

## 证据(README 行号)

> L5: Type what you want to learn, or attach your own notes. OpenProfessor maps the ideas you cannot skip, teaches each on
> L30: - **No server, no account.** OpenProfessor is a static page. Your progress stays in your browser (or in your Claude
> L55: |**Ollama** (local, free)|Ollama running on your computer|OpenProfessor talks to Ollama's own API, asks for a 16k c

## 星数曲线

```mermaid
xychart-beta
    title "josetrejor-cmyk/openprofessor 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `009bae65ca23` · [字段定义](../../DATASET.md)*
