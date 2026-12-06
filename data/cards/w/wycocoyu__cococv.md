# wycocoyu/cococv

⭐ 190 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/wycocoyu/cococv) · [官网](https://cococv.cn) · 个人维护 · 中文 README

**面向求职者的 AI 简历工作室：对话成稿并导出 LaTeX PDF**

全栈 AI 简历平台：自然语言对话或 PDF/图片解析生成简历，输出逐字引用的可解释 ATS 诊断与增量改写，经服务端 XeLaTeX+CTeX 编译为出版级 PDF，并提供 27 套模板与本地隐私脱敏。面向工程师与求职者，支持 BYOK 免登录使用；另有 CLI 双入口与可安装到 Codex/Claude Code 等宿主的 Agent Skill，无 XeLaTeX 时可导出 HTML/PNG。需自备 DeepSeek 与智谱 API Key，多用户认证栈为可选组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话成稿与 PDF/截图解析生成简历（glm-ocr + glm-4.6v）
- 逐字引用的可解释 ATS 诊断与按 JD 定向改写
- 服务端 XeLaTeX+CTeX 编译，注入 /ToUnicode CMap 支持中文可复制检索
- CLI 与 Agent Skill 适配 Codex、Claude Code、Cursor 等宿主

## 适用场景

- 从零对话生成一份可编辑的 LaTeX 简历
- 对照岗位 JD 做可解释的 ATS 检查与定向改写
- 把旧 PDF/Word 简历解析后重排版为新模板
- 在编码 Agent 中用 resume-agent skill 本地生成简历

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L29: **CocoCV（原 Resume-Agent）** 是一个面向工程师与求职者打造的**全栈 AI 简历工作室**。它将「**自然语言对话成稿 / 多模态 PDF 与图片导入 → 逐字引用的可解释 ATS 诊断 → 增量式定向改写
> L35: |💬 **进程内 Pi-Core 智能体协同**|单协程线性事件流驱动的进程内 Agent 运行时，支持一句话从零成稿、PDF/截图版面解析（`glm-ocr` + `glm-4.6v`）、对照岗位 JD 输出可解释诊断报告与 A

## 星数曲线

```mermaid
xychart-beta
    title "wycocoyu/cococv 星数(近 10 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06"]
    y-axis "stars" 180 --> 191
    line [181, 182, 183, 185, 186, 187, 188, 189, 190, 190]
```

2026-11-16 181 → 2026-12-06 190（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c6cb26ae9c75` · [字段定义](../../DATASET.md)*
